# Bases de datos:
**Product:**
* id (PK): Long
* name: string(255)
* cathegory: ENUM
* available: boolean
* stock: int
* description: string(255)
* image: string(255)
* price: BigDecimal

**User:**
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

**Order_Product:**
* productId (FK): Long
* orderId (FK): Long 
* quantity: int

**Order:**
* id (PK): Long
* userId (FK): Long
* total: BigDecimal

**Invoice:**
* id (PK): Long
* orderId (FK): Long (UNIQUE)
* invoiceNumber: string (255)
* amount: decimal
* paidAt: datetime
