# Testing

## Requirements

- Java 21 
- The repository's Maven Wrapper

## Run the complete test suite

From the repository root, run the Maven Wrapper.

**Windows PowerShell:**

```powershell
.\mvnw.cmd test
```

## Test types in the project

The current suite includes:

- **Unit tests** for service logic, entities, mappers, and value objects. Many service tests use Mockito to isolate the class under test from repositories and other dependencies.
- **MVC/controller tests** using Spring MVC's test support to exercise HTTP routes and inspect responses without starting a separate server.
- **Integration tests** using `@SpringBootTest`, including tests that start the application on a random port. These cover application startup, authentication, authorization, CSRF behavior, and public endpoints.

## Current test coverage by area

| Area | Examples of existing tests |
| --- | --- |
| Application startup | `AppTests` |
| Authentication and security | `AuthIntegrationTest`, `SecurityIntegrationTest`, `PublicEndpointsIntegrationTest`, `CsrfCookieIntegrationTest` |
| Users and profiles | `UserControllerTest`, `UserServiceTest`, `UserServiceUpdateTest`, `UserProfileServiceTest` |
| Roles and mapping | `RoleEntityTest`, `UserMapperTest` |
| Orders and tickets | `OrderControllerTest`, `OrderServiceTest`, `OrderProductIdTest`, `TicketControllerTest` |
| Products | `ProductControllerTest`, `ProductServiceTest`, `ProductEntityTest` |
| Kitchen and delivery | `KitchenControllerTest`, `DeliveryControllerTest` |
| Tables | `TableControllerTest`, `TableServiceTest`, `TableEntityTest` |
| Invoices | `InvoiceControllerTest`, `InvoiceServiceTest`, `InvoiceEntityTest` |


## Test and coverage screenshots

