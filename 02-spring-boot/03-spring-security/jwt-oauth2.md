# Spring Security: JWT & OAuth2

---

## JWT (JSON Web Token)

### Yapısı

```
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIxMjMiLCJyb2xlIjoiVVNFUiIsImV4cCI6MTcwMH0.abc123

Header.Payload.Signature

Header:  { "alg": "HS256", "typ": "JWT" }
Payload: { "sub": "123", "role": "USER", "exp": 1700000000 }
Signature: HMACSHA256(base64(header) + "." + base64(payload), secret)
```

### JWT Flow

```
1. Login:
   Client → POST /auth/login { username, password }
   Server → Validate → Create JWT → Return token

2. Authenticated Request:
   Client → GET /orders { Authorization: Bearer <token> }
   Server → Validate JWT (signature, expiry) → Process

3. Refresh:
   Access token: 15 dakika
   Refresh token: 7 gün (DB'de saklanır)
   Access expire → Refresh token ile yeni access token al
```

### Spring Boot Implementasyonu

```java
// JWT Utility
@Component
public class JwtUtil {
    @Value("${jwt.secret}")
    private String secret;

    private static final long EXPIRY = 15 * 60 * 1000;  // 15 dakika

    public String generate(Long userId, String role) {
        return Jwts.builder()
            .setSubject(userId.toString())
            .claim("role", role)
            .setIssuedAt(new Date())
            .setExpiration(new Date(System.currentTimeMillis() + EXPIRY))
            .signWith(getKey())
            .compact();
    }

    public Claims validate(String token) {
        return Jwts.parserBuilder()
            .setSigningKey(getKey())
            .build()
            .parseClaimsJws(token)
            .getBody();
        // Hatalıysa: JwtException → 401
    }

    private Key getKey() {
        return Keys.hmacShaKeyFor(secret.getBytes());
    }
}

// JWT Filter
@Component
@RequiredArgsConstructor
public class JwtAuthFilter extends OncePerRequestFilter {
    private final JwtUtil jwtUtil;

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain chain) throws IOException, ServletException {
        String header = request.getHeader("Authorization");

        if (header != null && header.startsWith("Bearer ")) {
            String token = header.substring(7);
            try {
                Claims claims = jwtUtil.validate(token);
                Long userId = Long.parseLong(claims.getSubject());
                String role = claims.get("role", String.class);

                UsernamePasswordAuthenticationToken auth =
                    new UsernamePasswordAuthenticationToken(
                        userId, null,
                        List.of(new SimpleGrantedAuthority("ROLE_" + role))
                    );
                SecurityContextHolder.getContext().setAuthentication(auth);
            } catch (JwtException e) {
                response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
                return;
            }
        }

        chain.doFilter(request, response);
    }
}

// Security Config
@Configuration
@EnableWebSecurity
@RequiredArgsConstructor
public class SecurityConfig {
    private final JwtAuthFilter jwtAuthFilter;

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        return http
            .csrf(csrf -> csrf.disable())
            .sessionManagement(sm -> sm
                .sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/auth/**").permitAll()
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class)
            .build();
    }
}
```

---

## OAuth2 (Authorization Framework)

### Kavramlar

```
Resource Owner: Kullanıcı (verinin sahibi)
Client: Uygulamamız (Google ile login yapmak isteyen)
Authorization Server: Google / Facebook (token üretir)
Resource Server: Google API (token'la erişilen)
```

### Authorization Code Flow (En Güvenli)

```
1. Kullanıcı "Google ile giriş yap" tıklar
2. App → Google Authorization URL'e redirect
   → https://accounts.google.com/o/oauth2/auth?
     client_id=...&redirect_uri=...&scope=email&response_type=code

3. Kullanıcı Google'da izin verir
4. Google → App'in redirect_uri'sine `code` ile döner
   → https://myapp.com/callback?code=abc123

5. App (backend) → Google'a code + client_secret gönderir
   → POST https://oauth2.googleapis.com/token
   → { access_token, id_token, refresh_token }

6. App → access_token ile Google API'den user bilgisini alır
7. App kendi JWT'sini üretir → client'a verir
```

```java
// Spring Security OAuth2 Client
@Configuration
public class OAuth2Config {
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        return http
            .oauth2Login(oauth2 -> oauth2
                .successHandler(oAuth2LoginSuccessHandler)
            )
            .build();
    }
}

// Success Handler
@Component
public class OAuth2LoginSuccessHandler implements AuthenticationSuccessHandler {
    private final JwtUtil jwtUtil;
    private final UserService userService;

    @Override
    public void onAuthenticationSuccess(HttpServletRequest request,
                                        HttpServletResponse response,
                                        Authentication authentication) {
        OAuth2User oAuth2User = (OAuth2User) authentication.getPrincipal();
        String email = oAuth2User.getAttribute("email");

        // DB'de user var mı? Yoksa oluştur
        User user = userService.findOrCreate(email);

        // Kendi JWT'mizi üret
        String jwt = jwtUtil.generate(user.getId(), user.getRole().name());

        // Client'a redirect (token query param veya cookie ile)
        response.sendRedirect("/dashboard?token=" + jwt);
    }
}
```

---

## JWT vs Session Karşılaştırması

```
JWT (Stateless):
✅ Server'da state yok (scale kolay)
✅ Microservice'ler arası kolay (her servis doğrulayabilir)
✅ Mobile/SPA uyumlu
❌ Logout sorunu (token geçerli kalır, blacklist gerekir)
❌ Token büyük (header'da taşınır)
❌ Secret key yönetimi kritik

Session (Stateful):
✅ Logout anında (session sil)
✅ Küçük cookie (session ID)
❌ Server'da state (scale'de sticky session veya distributed cache)
❌ Microservice'ler arası zor (session paylaşımı)

Büyük ölçekli sistemlerde: JWT (veya opaque token + introspection)
```

---

## Token Blacklist (JWT Logout)

```java
// JWT logout problemi: token geçerli ama kullanıcı logout oldu
// Çözüm: Redis blacklist

@Service
public class TokenBlacklistService {
    private final RedisTemplate<String, String> redis;

    public void blacklist(String token, long expirySeconds) {
        // Token expire olana kadar blacklist'te tut
        redis.opsForValue().set("blacklist:" + token, "1",
            expirySeconds, TimeUnit.SECONDS);
    }

    public boolean isBlacklisted(String token) {
        return redis.hasKey("blacklist:" + token);
    }
}

// Filter'da kontrol:
if (tokenBlacklistService.isBlacklisted(token)) {
    response.setStatus(SC_UNAUTHORIZED);
    return;
}
```

---

## Mülakat Soruları

**S: JWT ile refresh token nasıl çalışır?**
C: Access token kısa (15dk), refresh token uzun (7gün) ve DB'de.
   Access expire → refresh token ile yeni access token al.
   Logout → refresh token DB'den sil + access token blacklist.
   Refresh token rotation: her kullanımda yeni refresh token ver.

**S: JWT'yi nerede saklarsın? (Cookie vs LocalStorage)**
C: HttpOnly Cookie (tercihli): XSS'e karşı güvenli (JS erişemez).
   LocalStorage: Basit ama XSS riski.
   Cookie + SameSite=Strict → CSRF koruması da var.

**S: Microservice'ler arası auth nasıl?**
C: Service-to-service: JWT (veya mTLS).
   API Gateway'de doğrulama → downstream service'lere userId header ile ilet.
   Downstream service token doğrulamaz, userId'yi güvenir (internal network).
