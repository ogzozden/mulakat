# Spring Boot Testing

---

## Test Piramidi

```
        /\
       /  \
      / E2E \       ← Az, yavaş, kırılgan
     /────────\
    /Integration\   ← Orta, DB/HTTP test
   /────────────\
  /  Unit Tests  \  ← Çok, hızlı, izole
 /────────────────\
```

**Getir pratiği:**
- Unit test: %80+ coverage (critical business logic %100)
- Integration test: API endpoint'leri, DB katmanı
- E2E: Staging ortamında kritik flow'lar
- TestRails: Test case dokümantasyonu

---

## Unit Testing

```java
// JUnit 5 + Mockito + AssertJ

@ExtendWith(MockitoExtension.class)
class BasketServiceTest {

    @Mock
    private BasketRepository basketRepository;

    @Mock
    private PricingService pricingService;

    @InjectMocks
    private BasketService basketService;

    @Test
    void should_addItem_when_basketIsValid() {
        // Arrange
        Basket basket = createBasketWithItems(2);
        BasketItem newItem = createItem(ProductId.of(10L), Quantity.of(1));
        when(basketRepository.findById(basket.getId())).thenReturn(Optional.of(basket));
        when(basketRepository.save(any())).thenAnswer(i -> i.getArgument(0));

        // Act
        Basket result = basketService.addItem(basket.getId(), newItem);

        // Assert
        assertThat(result.getItems()).hasSize(3);
        verify(basketRepository).save(basket);
    }

    @Test
    void should_throwException_when_maxItemCountExceeded() {
        Basket basket = createBasketWithItems(10);  // Max = 10
        BasketItem newItem = createItem(ProductId.of(11L), Quantity.of(1));
        when(basketRepository.findById(basket.getId())).thenReturn(Optional.of(basket));

        assertThatThrownBy(() -> basketService.addItem(basket.getId(), newItem))
            .isInstanceOf(MaxItemCountExceededException.class)
            .hasMessageContaining("maximum");

        verify(basketRepository, never()).save(any());  // Save çağrılmamalı
    }

    // Domain test — Spring yok, DB yok, hızlı!
    @Test
    void should_calculateCorrectTotal_when_promotionApplied() {
        Basket basket = Basket.builder()
            .userId(UserId.of(1L))
            .build();
        basket.addItem(new BasketItem(ProductId.of(1L), Quantity.of(2), Money.of(50)));
        // 2 × 50 = 100₺

        Promotion tenOff = new PercentagePromotion(10);
        basket.applyPromotion(tenOff);

        assertThat(basket.getTotalAmount()).isEqualByComparingTo(Money.of(90));
    }
}
```

---

## Integration Testing

```java
// Spring Boot Integration Test — Real Spring Context
@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)
@TestMethodOrder(MethodOrderer.OrderAnnotation.class)
class OrderControllerIntegrationTest {

    @Autowired
    private TestRestTemplate restTemplate;

    @Autowired
    private OrderRepository orderRepository;

    @Test
    @Order(1)
    void should_createOrder_when_validRequest() {
        CreateOrderRequest request = CreateOrderRequest.builder()
            .userId(1L)
            .basketId(1L)
            .build();

        ResponseEntity<OrderResponse> response = restTemplate.postForEntity(
            "/api/orders", request, OrderResponse.class);

        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.CREATED);
        assertThat(response.getBody().getOrderId()).isNotNull();
        assertThat(orderRepository.count()).isEqualTo(1);
    }

    @Test
    @Order(2)
    void should_return404_when_orderNotFound() {
        ResponseEntity<ErrorResponse> response = restTemplate.getForEntity(
            "/api/orders/99999", ErrorResponse.class);

        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.NOT_FOUND);
        assertThat(response.getBody().getCode()).isEqualTo("ORDER_NOT_FOUND");
    }
}
```

### Testcontainers ile Gerçek DB

```java
@SpringBootTest
@Testcontainers
class OrderRepositoryIntegrationTest {

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:15")
        .withDatabaseName("testdb");

    @Container
    static GenericContainer<?> redis = new GenericContainer<>("redis:7")
        .withExposedPorts(6379);

    @DynamicPropertySource
    static void properties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
        registry.add("spring.data.redis.host", redis::getHost);
        registry.add("spring.data.redis.port", () -> redis.getMappedPort(6379));
    }

    @Autowired
    private OrderRepository orderRepository;

    @Test
    void should_saveAndRetrieveOrder() {
        Order order = Order.builder().userId(1L).status(PENDING).build();
        Order saved = orderRepository.save(order);

        Optional<Order> found = orderRepository.findById(saved.getId());

        assertThat(found).isPresent();
        assertThat(found.get().getUserId()).isEqualTo(1L);
    }
}
```

### MockMvc ile Controller Test

```java
@WebMvcTest(OrderController.class)
class OrderControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockBean
    private OrderService orderService;

    @Test
    void should_return201_when_orderCreated() throws Exception {
        OrderResponse response = OrderResponse.builder()
            .orderId(1L).status("PENDING").build();
        when(orderService.createOrder(any())).thenReturn(response);

        mockMvc.perform(post("/api/orders")
                .contentType(MediaType.APPLICATION_JSON)
                .content("""
                    {
                        "userId": 1,
                        "basketId": 1
                    }
                    """))
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.orderId").value(1))
            .andExpect(jsonPath("$.status").value("PENDING"));
    }

    @Test
    void should_return400_when_userIdMissing() throws Exception {
        mockMvc.perform(post("/api/orders")
                .contentType(MediaType.APPLICATION_JSON)
                .content("""{ "basketId": 1 }"""))
            .andExpect(status().isBadRequest())
            .andExpect(jsonPath("$.code").value("VALIDATION_ERROR"));
    }
}
```

---

## Kafka Test

```java
@SpringBootTest
@EmbeddedKafka(partitions = 1, topics = {"order-events"})
class OrderEventProducerTest {

    @Autowired
    private OrderEventProducer producer;

    @Autowired
    private EmbeddedKafkaBroker broker;

    @Test
    void should_publishEvent_when_orderCreated() {
        // Consumer ayarla
        Map<String, Object> consumerProps = KafkaTestUtils.consumerProps("test", "true", broker);
        Consumer<String, String> consumer = new DefaultKafkaConsumerFactory<>(
            consumerProps, new StringDeserializer(), new StringDeserializer()
        ).createConsumer();
        consumer.subscribe(List.of("order-events"));

        // Event publish et
        Order order = Order.builder().id(1L).userId(1L).build();
        producer.publishOrderCreated(order);

        // Consume et ve doğrula
        ConsumerRecord<String, String> record =
            KafkaTestUtils.getSingleRecord(consumer, "order-events");

        assertThat(record.value()).contains("\"orderId\":1");
        assertThat(record.key()).isEqualTo("1");  // orderId key
    }
}
```

---

## Test Best Practices

```java
// 1. Test İzolasyonu
@Transactional  // Her test sonrası rollback
@DirtiesContext // Context'i yenile (dikkatli: yavaş)

// 2. Test Data Builder
public static Order anOrder() {
    return Order.builder()
        .userId(1L)
        .status(PENDING)
        .totalAmount(Money.of(100))
        .build();
}
// Test'te: Order order = anOrder().toBuilder().userId(2L).build();

// 3. Parameterized Test
@ParameterizedTest
@CsvSource({
    "PENDING, true",
    "CONFIRMED, false",
    "CANCELLED, false"
})
void should_checkCancellable(String status, boolean expected) {
    Order order = anOrder().toBuilder().status(OrderStatus.valueOf(status)).build();
    assertThat(order.isCancellable()).isEqualTo(expected);
}

// 4. @Nested ile organize test sınıfı
@Nested
class WhenBasketIsEmpty {
    @Test void should_throwException_when_checkout() { }
}

@Nested
class WhenBasketHasItems {
    @Test void should_calculateCorrectTotal() { }
    @Test void should_applyDiscount() { }
}
```

---

## Mülakat Soruları

**S: Unit test mi Integration test mi daha önemli?**
C: Her ikisi de. Unit: hızlı, izole, edge case'ler için.
   Integration: gerçek DB/HTTP ile, sistem entegrasyonu için.
   Piramit: çok unit, az integration, minimal E2E.
   Business logic unit test. DB query integration test.

**S: Test coverage %80 yeterli mi?**
C: Coverage metric değil hedef.
   %80+ genel, kritik business logic %100.
   Coverage yüksek ama anlamsız test (sadece satır çalıştırıyor) → faydasız.
   Edge case'leri, hata path'lerini test et.

**S: Flaky test nedir, nasıl fix edersin?**
C: Bazen pass bazen fail. Sebebi: time-dependent, race condition,
   shared state, external service. Fix: izole et, mock kullan,
   deterministic data, Testcontainers ile real DB (in-memory yerine).
