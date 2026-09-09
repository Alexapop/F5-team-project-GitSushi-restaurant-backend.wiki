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
* password: string(255)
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
<img width="565" height="402" alt="Captura de pantalla 2026-09-09 012700" src="https://github.com/user-attachments/assets/280f7b94-8a37-453d-bca0-1df26e833f68" />

## Diagrama patas de gallo
<img width="389" height="479" alt="Captura de pantalla(2) 2026-09-09 014944" src="https://github.com/user-attachments/assets/74dd26b1-0992-435b-8248-2419ff645fc3" />