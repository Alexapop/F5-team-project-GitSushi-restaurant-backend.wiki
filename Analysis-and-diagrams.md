# Bases de datos:
**Product**
* id (PK): Long
* name: string(255)
* cathegory: ENUM
* available: boolean
* stock: int
* description: string(255)
* image: string(255)
* price: BigDecimal

**User**
* id (PK): Long
* first_name: string(255)
* last_name: string(255)
* address: string(255)
* postal_code: string(255)
* city: string(255)
* email: string(255)
* typeId (FK): Long

**Type:**
* id (PK): Long
* name: string(255)

**Order_Product**
* productId (FK): Long
* orderId (FK): Long 
* quantity: int

**Order**
* id (PK): Long
* userId (FK): Long
* total: BigDecimal

**Invoice**
* id (PK): Long
* orderId (FK): Long (UNIQUE)
* invoiceNumber: string(255)
* amount: decimal
* paidAt: datetime


***

# Proporcionalidad:
* User (N) - Type (1):
Un **usuario** solo puede tener un **tipo**, pero un mismo **tipo** puede repetirse en varios **usuarios**.
* User (1) - Order (N):
Un **usuario** puede tener varias **ordenes**, pero una **orden** es única para un **usuario**.
* Product (N) - Order (M):
En una sola **orden** pueden ir varios **productos**, y un mismo **producto** puede estar en varias **ordenes**.
* Invoice (1) - Order (1):
Una **orden** solo puede tener una **factura**, y lo mismo una **factura** solo puede estar en una **orden**.


***

# Diagramas:
## Diagrama chen
erDiagram
    TYPE {
        Long id PK
        string name
    }

    USER {
        Long id PK
        string first_name
        string last_name
        string address
        string postal_code
        string city
        string email
    }

    ORDER {
        Long id PK
        BigDecimal total
    }

    INVOICE {
        Long id PK
        string invoiceNumber
        decimal amount
        datetime paidAt
    }

    PRODUCT {
        Long id PK
        string name
        ENUM cathegory
        boolean available
        int stock
        string description
        string image
        BigDecimal price
    }

    %% Relaciones en Notación Chen
    TYPE ||--|{ USER : "Tiene (1:N)"
    USER ||--|{ ORDER : "Realiza (1:N)"
    ORDER ||--|| INVOICE : "Genera (1:1)"
    ORDER }|--|{ PRODUCT : "Contiene (N:M, attr: quantity)"
