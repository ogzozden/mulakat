# Graph Databases — Neo4j

---

## Nedir?

Node (düğüm) ve Edge (ilişki) ile veri modeli.
İlişkiler birinci sınıf vatandaş — join overhead yok.

```
(User:Ali)-[:FOLLOWS]->(User:Mehmet)
(User:Ali)-[:PURCHASED]->(Product:Burger)
(Product:Burger)-[:IN_CATEGORY]->(Category:FastFood)
(Restaurant:BurgerKing)-[:SELLS]->(Product:Burger)
```

---

## Ne Zaman Graph DB?

```
✅ Kullan:
- Sosyal ağ (follower, friend)
- Fraud detection (şüpheli bağlantı zinciri)
- Öneri sistemi (müşteri → ürün → benzer ürün)
- Yetki/rol hiyerarşisi (RBAC)
- Supply chain (tedarik zinciri)
- Yol bulma (navigasyon, en kısa rota)

❌ Kullanma:
- Basit CRUD (overkill)
- Aggregate operations (SQL daha iyi)
- Yüksek write throughput

Getir bağlantısı:
- Restaurant recommendation: Kullanan kullanıcılar → benzer kullanıcılar → önerilen
- Fraud: Aynı IP'den birden fazla hesap → şüpheli pattern
```

---

## Cypher Query Dili

```cypher
-- Node oluştur
CREATE (u:User {id: 1, name: "Ali", email: "ali@test.com"})
CREATE (r:Restaurant {id: 456, name: "Burger King"})

-- İlişki oluştur
MATCH (u:User {id: 1}), (r:Restaurant {id: 456})
CREATE (u)-[:ORDERED_FROM {count: 5, lastDate: date()}]->(r)

-- Kullanıcının sipariş verdiği restoranlar
MATCH (u:User {id: 1})-[:ORDERED_FROM]->(r:Restaurant)
RETURN r.name, r.rating
ORDER BY r.rating DESC

-- Öneri: "Bu kullanıcı gibi kullanıcılar hangi restoranları seviyor?"
MATCH (me:User {id: 1})-[:ORDERED_FROM]->(r:Restaurant)
      <-[:ORDERED_FROM]-(similar:User)
      -[:ORDERED_FROM]->(recommended:Restaurant)
WHERE NOT (me)-[:ORDERED_FROM]->(recommended)
RETURN recommended.name, COUNT(similar) AS score
ORDER BY score DESC
LIMIT 10

-- Fraud Detection: Aynı IP'den gelen hesaplar
MATCH (ip:IPAddress {address: "192.168.1.1"})<-[:USED_IP]-(u:User)
WITH ip, COLLECT(u) AS users
WHERE SIZE(users) > 3  -- 3'ten fazla hesap
RETURN ip.address, [u IN users | u.name] AS suspects

-- En kısa yol (6 degrees of separation)
MATCH path = shortestPath(
    (alice:User {name: "Alice"})-[*]-(bob:User {name: "Bob"})
)
RETURN length(path), [n IN nodes(path) | n.name]
```

---

## Neo4j + Spring Data

```java
@Node("User")
public class UserNode {
    @Id
    private Long id;
    private String name;

    @Relationship(type = "ORDERED_FROM", direction = OUTGOING)
    private List<RestaurantRelationship> restaurants;
}

@RelationshipProperties
public class RestaurantRelationship {
    @TargetNode
    private RestaurantNode restaurant;
    private int orderCount;
    private LocalDate lastOrderDate;
}

// Repository
@Repository
public interface UserGraphRepository extends Neo4jRepository<UserNode, Long> {

    @Query("MATCH (u:User {id: $userId})-[:ORDERED_FROM]->(r:Restaurant) " +
           "<-[:ORDERED_FROM]-(similar:User)-[:ORDERED_FROM]->(rec:Restaurant) " +
           "WHERE NOT (u)-[:ORDERED_FROM]->(rec) " +
           "RETURN rec LIMIT 10")
    List<RestaurantNode> findRecommendations(@Param("userId") Long userId);
}
```

---

## Mülakat Soruları

**S: Graph DB'nin avantajı nedir SQL'e karşı?**
C: İlişki derinliği arttıkça SQL'de JOIN sayısı artar → yavaşlar.
   Graph DB'de "3 hop" (A→B→C→D) native olarak hızlı.
   "Arkadaşlarımın arkadaşlarının sipariş verdiği restoranlar"
   SQL'de 3 JOIN + GROUP BY → graph DB'de tek Cypher query.

**S: Fraud detection için neden graph?**
C: Fraud pattern'lar ilişki tabanlı: aynı IP, aynı cihaz, aynı kart.
   Graph DB'de "bu node'a bağlı şüpheli pattern var mı?" çok hızlı.
   SQL'de self-join zincirleri → yavaş ve karmaşık.
