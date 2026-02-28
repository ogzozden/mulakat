# MongoDB — Derinlemesine

---

## Data Modeling

### Embed vs Reference

```javascript
// EMBED: Birlikte okunan, birlikte güncellenen
// Order → items (her zaman beraber)
{
    _id: ObjectId("..."),
    orderId: "ORD-123",
    userId: "USR-456",
    items: [               // Embedded — join yok!
        { productId: "P1", name: "Burger", price: 75, qty: 2 },
        { productId: "P2", name: "Kola", price: 15, qty: 1 }
    ],
    totalAmount: 165,
    status: "DELIVERED"
}

// REFERENCE: Ayrı güncellenen, ayrı okunan
// Product catalog — her order'da kopyalanmaz, ID ile ref
{
    _id: ObjectId("..."),
    orderId: "ORD-123",
    restaurantId: ObjectId("REST-789")  // Reference → ayrı collection
}

// Kural:
// "Bir ile one" → Embed
// "Bir ile many" → Embed (sayı az ve bounded ise)
// "Many ile many" → Reference
// Büyük embed → Reference (16MB BSON limit)
```

---

## Aggregation Pipeline

```javascript
// Restoran bazında sipariş istatistikleri
db.orders.aggregate([
    // Stage 1: Filter
    { $match: {
        createdAt: { $gte: new Date("2024-01-01") },
        status: "DELIVERED"
    }},

    // Stage 2: Group
    { $group: {
        _id: "$restaurantId",
        totalOrders: { $sum: 1 },
        totalRevenue: { $sum: "$totalAmount" },
        avgOrderValue: { $avg: "$totalAmount" }
    }},

    // Stage 3: Sort
    { $sort: { totalRevenue: -1 } },

    // Stage 4: Limit
    { $limit: 10 },

    // Stage 5: Lookup (Join)
    { $lookup: {
        from: "restaurants",
        localField: "_id",
        foreignField: "_id",
        as: "restaurant"
    }},

    // Stage 6: Project
    { $project: {
        restaurantName: { $arrayElemAt: ["$restaurant.name", 0] },
        totalOrders: 1,
        totalRevenue: 1,
        avgOrderValue: { $round: ["$avgOrderValue", 2] }
    }}
]);
```

---

## Indexing

```javascript
// Single field
db.orders.createIndex({ userId: 1 });           // Ascending
db.orders.createIndex({ createdAt: -1 });       // Descending

// Compound — sıra önemli!
db.orders.createIndex({ userId: 1, createdAt: -1 });
// userId sorguları + (userId + createdAt) sorguları için iyi
// Sadece createdAt için → bu index kullanılmaz

// TTL Index — Otomatik silme
db.baskets.createIndex(
    { expiresAt: 1 },
    { expireAfterSeconds: 0 }
);
// expiresAt geçince doküman silinir
// Getir: basket TTL ile 90M kayıt → silindi

// Text Index — Full text search
db.restaurants.createIndex({ name: "text", description: "text" });
db.restaurants.find({ $text: { $search: "burger" } });

// Partial Index
db.orders.createIndex(
    { userId: 1 },
    { partialFilterExpression: { status: { $in: ["PENDING", "CONFIRMED"] } } }
);
// Sadece aktif siparişler için index → küçük, hızlı
```

---

## Transactions

```javascript
// MongoDB 4.0+ Multi-document transactions
const session = await client.startSession();
session.startTransaction();

try {
    // İki collection'da atomik güncelleme
    await orders.insertOne({
        orderId: "ORD-123",
        basketId: "BASKET-456",
        status: "CONFIRMED"
    }, { session });

    await baskets.updateOne(
        { _id: "BASKET-456" },
        { $set: { status: "CHECKED_OUT" } },
        { session }
    );

    await session.commitTransaction();
} catch (error) {
    await session.abortTransaction();
    throw error;
} finally {
    session.endSession();
}
```

---

## Write Concern & Read Concern

```javascript
// Write Concern — Kaç node onaylamalı?
db.orders.insertOne(order, {
    writeConcern: {
        w: "majority",    // Majority node onaylamalı (replica set)
        j: true,          // Journal'a yazılmalı (disk durability)
        wtimeout: 5000    // 5 saniye timeout
    }
});

// w: 1 → Sadece primary onaylar (hızlı, düşük durability)
// w: "majority" → Majority onaylar (daha güvenli)
// w: 0 → Fire and forget (en hızlı, güvenli değil)

// Read Concern — Hangi data'yı oku?
db.orders.find(query).readConcern("majority")
// "local" → Primary'deki en son (en hızlı, stale olabilir)
// "majority" → Majority'nin onayladığı (daha güvenli)
// "linearizable" → En güncel (en yavaş)
```

---

## Change Streams (Real-time)

```javascript
// Collection değişikliklerini dinle
const pipeline = [
    { $match: {
        "operationType": { $in: ["insert", "update"] },
        "fullDocument.status": "DELIVERED"
    }}
];

const changeStream = db.orders.watch(pipeline, {
    fullDocument: "updateLookup"  // Güncellenen full document'ı al
});

changeStream.on("change", (change) => {
    console.log("Order delivered:", change.fullDocument.orderId);
    analyticsService.trackDelivery(change.fullDocument);
});

// Kullanım: Outbox pattern, real-time notifications
// Debezium MongoDB connector da Change Streams kullanır
```

---

## Schema Validation

```javascript
// MongoDB schema validation
db.createCollection("orders", {
    validator: {
        $jsonSchema: {
            bsonType: "object",
            required: ["userId", "status", "items"],
            properties: {
                userId: { bsonType: "string" },
                status: {
                    enum: ["PENDING", "CONFIRMED", "DELIVERED", "CANCELLED"]
                },
                items: {
                    bsonType: "array",
                    minItems: 1
                },
                totalAmount: {
                    bsonType: "double",
                    minimum: 0
                }
            }
        }
    },
    validationAction: "error"  // Geçersiz döküman → hata
});
```

---

## Performance Tips

```javascript
// 1. Projection — Sadece gerekli field'lar
db.orders.find(
    { userId: "USR-123" },
    { orderId: 1, status: 1, totalAmount: 1, _id: 0 }
);

// 2. hint() — Belirli index'i zorla
db.orders.find({ userId: "USR-123" }).hint({ userId: 1 });

// 3. Explain — Query analizi
db.orders.find({ userId: "USR-123" }).explain("executionStats");
// executionStats.totalDocsExamined vs totalDocsReturned
// Büyük fark → index sorunu (scan to return ratio)

// 4. Bulk Write — Çoklu yazma optimizasyonu
const bulkOps = orders.map(order => ({
    insertOne: { document: order }
}));
db.orders.bulkWrite(bulkOps, { ordered: false });  // Paralel

// 5. Limit + Sort — Index ile birlikte
db.orders.find({ userId: "USR-123" })
    .sort({ createdAt: -1 })
    .limit(20);
// createIndex({ userId: 1, createdAt: -1 }) → optimal
```

---

## Getir Deneyimi

```
Basket collection:
- 20M aktif basket, 40GB
- TTL Index: 30 gün sonra expire
- Redis JSON ile popular basket cache
- Write concern: w:1 (hız öncelikli, eventual durability)

Order collection (MongoDB):
- 400M kayıt → Optimization inisiyatifi
- Archiving: eski kayıtlar S3/Glacier'a
- TTL + data lifecycle management RFC
- Initial sync: 3 gecelik operasyon

Audit log:
- MongoDB'den AWS Firehose'a taşındı
- Maliyet optimizasyonu
- S3'e Parquet formatında → Athena ile query
```

---

## Mülakat Soruları

**S: MongoDB'de transaction ne zaman kullanırsın?**
C: Birden fazla collection atomik güncelleme gerektiğinde.
   Ama transaction MongoDB'de pahalı (distributed lock).
   Mümkünse denormalize et (embed) → single document = atomik.
   Zorunluysa transaction + write concern majority.

**S: Query yavaş, nasıl optimize edersin?**
C: explain("executionStats") ile bak.
   totalDocsExamined >> totalDocsReturned → index yok veya yanlış.
   Index ekle, partial index düşün.
   Projection: gereksiz field'ları çekme.
   Atlas monitoring: slow query alert, scan to return ratio.

**S: 40GB collection'ı nasıl temizledin?**
C: RFC yazdım. TTL implementasyonu için:
   1. Mevcut expired data: Batch delete (chunk'lar halinde, DB'yi zorlamadan)
   2. TTL Index ekle (yeni data otomatik expire)
   3. 3 gece, off-peak saatlerde
   4. Her batch sonrası checkpoint → interrupt güvenli
   5. Monitoring: disk kullanımı, query performance
