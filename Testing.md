# Testing Strategy

### Unit Tests (H2 Stub)
Located in `test/java/com/prym/backend/unit/`. Run with:
```bash
cd backend
./mvnw test
```

These use **H2 in-memory** as the stub database (configured in `test/resources/application.properties`). Service tests use **Mockito** to mock repository dependencies. Controller tests use **MockMvc** to test HTTP endpoints in isolation.

**Coverage:**
- `unit/service/`: AuthServiceTest, BuyerServiceTest, SellerServiceTest, GroupServiceTest, GroupServiceExtendedTest, CowServiceTest, CowTypeServiceTest, CertificationServiceTest, RatingServiceTest, SessionServiceTest
- `unit/controller/`: LoginTest, RegisterTest, AuthControllerExtendedTest, BuyerControllerTest, SellerControllerTest, GroupControllerTest, CowControllerTest, CowTypeControllerTest, CertificationControllerTest, RatingControllerTest
- `unit/util/`: ZipCodeUtilTest

### Integration Tests (Real PostgreSQL)
Located in `test/java/com/prym/backend/integration/`. Run with:
```bash
cd backend
./mvnw test "-Dspring.profiles.active=integration"
```

These test against the **real PostgreSQL database** using `@ActiveProfiles("integration")`. All tests use `@Transactional` to automatically roll back changes after each test, leaving the database clean.

**Coverage:**
- AuthServiceIntegrationTest
- BuyerServiceIntegrationTest
- SellerServiceIntegrationTest
- GroupServiceIntegrationTest
- CowServiceIntegrationTest
- RatingServiceIntegrationTest
