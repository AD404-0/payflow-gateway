# PayFlow Gateway - Data Models & API Reference

This document provides comprehensive information about data models, database entities, and API endpoints.

## Table of Contents

1. [Data Models](#data-models)
2. [Entity Relationships](#entity-relationships)
3. [API Endpoints Reference](#api-endpoints-reference)
4. [Request/Response Examples](#requestresponse-examples)
5. [Error Codes](#error-codes)

---

## Data Models

### Domain Models (DTOs)

#### PaymentRequest

Request object for processing payments.

```java
{
  "merchantId": "merchant-001",          // Required: Unique merchant identifier
  "amount": 99.99,                       // Required: Payment amount (decimal)
  "currency": "USD",                     // Required: ISO 4217 currency code
  "paymentMethodType": "CREDIT_CARD",    // Required: CREDIT_CARD | DEBIT_CARD | BANK_TRANSFER | DIGITAL_WALLET
  "customerEmail": "customer@example.com", // Required: Customer email
  "customerName": "John Doe",            // Required: Customer name
  "description": "Order #12345",         // Optional: Transaction description
  "referenceId": "ref-12345",            // Optional: Merchant's reference ID
  "ipAddress": "192.168.1.1",            // Optional: Client IP address
  "billingAddress": {                    // Optional but recommended
    "street": "123 Main St",
    "city": "New York",
    "state": "NY",
    "zipCode": "10001",
    "country": "US"
  },
  "creditCardDetails": {                 // Required if paymentMethodType is CREDIT_CARD/DEBIT_CARD
    "cardholderName": "John Doe",
    "cardNumber": "4111111111111111",    // 16 digits (will be encrypted)
    "expiryMonth": 12,                   // 1-12
    "expiryYear": 2025,                  // 4-digit year
    "cvv": "123"                         // 3-4 digits (will be encrypted)
  },
  "bankTransferDetails": {               // Required if paymentMethodType is BANK_TRANSFER
    "accountHolderName": "John Doe",
    "accountNumber": "123456789",        // Will be encrypted
    "routingNumber": "021000021",        // US routing number (will be encrypted)
    "accountType": "CHECKING"            // CHECKING | SAVINGS
  },
  "digitalWalletDetails": {              // Required if paymentMethodType is DIGITAL_WALLET
    "walletType": "APPLE_PAY",           // APPLE_PAY | GOOGLE_PAY | PAYPAL
    "token": "wallet_token_xyz123"       // Encrypted token from wallet provider
  }
}
```

#### PaymentResult

Response object after payment processing.

```java
{
  "transactionId": "txn_abc123def456",   // Unique transaction identifier
  "merchantId": "merchant-001",          // Associated merchant
  "status": "COMPLETED",                 // COMPLETED | FAILED | PENDING
  "amount": 99.99,                       // Transaction amount
  "currency": "USD",                     // Currency code
  "authorizationCode": "AUTH123456",     // Authorization code from processor
  "processorTransactionId": "proc_999",  // External processor ID
  "errorCode": null,                     // Error code (if failed)
  "errorMessage": null,                  // Error message (if failed)
  "timestamp": "2024-11-08T14:30:00Z",   // Processing timestamp
  "success": true                        // Boolean success indicator
}
```

#### MerchantRequest

Request for merchant operations.

```java
{
  "name": "Acme Corporation",            // Required: Business name
  "email": "contact@acme.com",           // Required: Contact email
  "webhookUrl": "https://api.acme.com/webhooks/payflow", // Optional: Webhook endpoint
  "webhookSecret": "secret_key_123",     // Optional: Webhook signature secret
  "testMode": false,                     // Optional: Test mode (default: false)
  "config": {                            // Optional: Additional configuration
    "maxTransactionAmount": 5000.00,
    "dailyTransactionLimit": 50000.00,
    "enableRefunds": true,
    "autoSettle": true
  }
}
```

#### MerchantResponse

Merchant details response.

```java
{
  "id": "merchant-001",                  // Merchant ID
  "name": "Acme Corporation",            // Business name
  "email": "contact@acme.com",           // Contact email
  "apiKey": "key_xxxxxxxxxxxxxx",        // API key (masked in responses)
  "status": "ACTIVE",                    // ACTIVE | INACTIVE | SUSPENDED
  "webhookUrl": "https://api.acme.com/webhooks/payflow",
  "testMode": false,
  "createdAt": "2024-01-01T00:00:00Z",   // Creation timestamp
  "updatedAt": "2024-11-08T00:00:00Z",   // Last update timestamp
  "config": {
    "maxTransactionAmount": 5000.00,
    "dailyTransactionLimit": 50000.00,
    "enableRefunds": true,
    "autoSettle": true
  }
}
```

#### RefundRequest

Request for refund operations.

```java
{
  "transactionId": "txn_abc123def456",   // Required: Original transaction ID
  "amount": 50.00,                       // Optional: Refund amount (null = full refund)
  "reason": "CUSTOMER_REQUEST",          // Required: Refund reason
  "notes": "Customer requested partial refund" // Optional: Internal notes
}
```

#### RefundResponse

Refund operation response.

```java
{
  "refundId": "ref_xyz789",              // Refund identifier
  "transactionId": "txn_abc123def456",   // Original transaction
  "amount": 50.00,                       // Refund amount
  "status": "COMPLETED",                 // PENDING | COMPLETED | FAILED
  "reason": "CUSTOMER_REQUEST",          // Refund reason
  "processorRefundId": "proc_ref_123",   // External processor refund ID
  "createdAt": "2024-11-08T14:35:00Z",   // Creation timestamp
  "completedAt": "2024-11-08T14:36:00Z"  // Completion timestamp
}
```

---

## Entity Relationships

### Database Entity Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                       MerchantEntity                                │
├─────────────────────────────────────────────────────────────────────┤
│ PK  id                          String (UUID)                       │
│     name                        String                              │
│     email                       String (Unique)                     │
│     apiKey                      String (Unique, Encrypted)          │
│     status                      Enum (ACTIVE, INACTIVE, SUSPENDED) │
│     webhookUrl                  String (URL)                        │
│     webhookSecret              String (Encrypted)                  │
│     testMode                   Boolean                             │
│     config                     JSON (Text)                         │
│     createdAt                  LocalDateTime                       │
│     updatedAt                  LocalDateTime                       │
│     deletedAt                  LocalDateTime (soft delete)         │
└──────────────────────────┬──────────────────────────────────────────┘
                           │ (1)
                           │ owns
                           │ (N)
        ┌──────────────────┴───────────────────┐
        │                                      │
        ▼ (N)                                  ▼ (N)
┌────────────────────────────────┐   ┌────────────────────────────────┐
│    TransactionEntity           │   │    PaymentMethodEntity         │
├────────────────────────────────┤   ├────────────────────────────────┤
│ PK  id              String      │   │ PK  id              String      │
│ FK  merchantId      String      │   │ FK  merchantId      String      │
│     referenceId     String      │   │     type            Enum        │
│     status          Enum        │   │     token           Blob        │
│     amount          BigDecimal  │   │     isDefault       Boolean     │
│     currency        String      │   │     isActive        Boolean     │
│     paymentMethodId String (FK) ├───┼─────────────────────────────────│
│     billingAddressId String (FK)│   │
│     authorizationCode String    │   │
│     processorTxnId  String      │   │
│     errorCode       String      │   │
│     errorMessage    String      │   │
│     customerEmail   String      │   │
│     customerName    String      │   │
│     ipAddress       String      │   │
│     description     String      │   │
│     createdAt       LocalDateTime   │
│     processedAt     LocalDateTime   │
│     expiresAt       LocalDateTime   │
│     updatedAt       LocalDateTime   │
└────────┬──────────────────────┘   └────────────────────────────────┘
         │ (1) owns (N)
         │
    ┌────┴────────────────────────────────────────┐
    │                                             │
    ▼ (N)                                         ▼ (N)
┌──────────────────────────────┐   ┌──────────────────────────────────┐
│     RefundEntity             │   │    TransactionEventEntity        │
├──────────────────────────────┤   ├──────────────────────────────────┤
│ PK  id              String    │   │ PK  id              String        │
│ FK  transactionId   String    │   │ FK  transactionId   String        │
│     amount          BigDecimal│   │     eventType       Enum          │
│     reason          Enum      │   │     fromStatus      Enum          │
│     status          Enum      │   │     toStatus        Enum          │
│     processorRefId  String    │   │     reason          String        │
│     createdAt       LocalDateTime │     metadata        JSON          │
│     completedAt     LocalDateTime │     createdAt       LocalDateTime │
└──────────────────────────────┘   └──────────────────────────────────┘

FK  billingAddressId (1) ─────────┐
                                  ▼
                         ┌──────────────────────┐
                         │ BillingAddressEntity │
                         ├──────────────────────┤
                         │ PK  id      String   │
                         │     street  String   │
                         │     city    String   │
                         │     state   String   │
                         │     zipCode String   │
                         │     country String   │
                         │     createdAt TS     │
                         └──────────────────────┘
```

### Entity Details

#### TransactionEntity

Complete transaction record in database.

```java
@Entity
@Table(name = "transactions", indexes = {
    @Index(name = "idx_merchant_id", columnList = "merchant_id"),
    @Index(name = "idx_status", columnList = "status"),
    @Index(name = "idx_created_at", columnList = "created_at"),
    @Index(name = "idx_merchant_created", columnList = "merchant_id,created_at")
})
public class TransactionEntity {
    @Id
    private String id;                           // UUID
    
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "merchant_id", nullable = false)
    private MerchantEntity merchant;             // Associated merchant
    
    @Column(name = "reference_id", length = 255)
    private String referenceId;                  // Merchant's reference
    
    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private TransactionStatus status;            // Current status
    
    @Column(name = "amount", precision = 19, scale = 2, nullable = false)
    private BigDecimal amount;                   // Transaction amount
    
    @Column(name = "currency", length = 3, nullable = false)
    private String currency;                     // ISO 4217 code
    
    @Enumerated(EnumType.STRING)
    @Column(name = "payment_method_type", nullable = false)
    private PaymentMethodType paymentMethodType; // Payment type
    
    @Column(name = "authorization_code", length = 255)
    private String authorizationCode;            // Auth code from processor
    
    @Column(name = "processor_transaction_id", length = 255, unique = true)
    private String processorTransactionId;       // External processor ID
    
    @Column(name = "error_code", length = 50)
    private String errorCode;                    // Error code (if failed)
    
    @Column(name = "error_message", columnDefinition = "TEXT")
    private String errorMessage;                 // Error message (if failed)
    
    @OneToMany(mappedBy = "transaction", cascade = CascadeType.ALL)
    private List<RefundEntity> refunds;          // Associated refunds
    
    @OneToMany(mappedBy = "transaction", cascade = CascadeType.ALL)
    private List<TransactionEventEntity> events; // Event audit trail
    
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "payment_method_id")
    private PaymentMethodEntity paymentMethod;   // Payment method used
    
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "billing_address_id")
    private BillingAddressEntity billingAddress; // Billing address
    
    @Column(name = "customer_email", length = 255)
    private String customerEmail;                // Customer email
    
    @Column(name = "customer_name", length = 255)
    private String customerName;                 // Customer name
    
    @Column(name = "ip_address", length = 50)
    private String ipAddress;                    // Client IP
    
    @Column(name = "description", columnDefinition = "TEXT")
    private String description;                  // Description
    
    @Column(name = "created_at", nullable = false)
    private LocalDateTime createdAt;             // Created timestamp
    
    @Column(name = "processed_at")
    private LocalDateTime processedAt;           // Processing completed
    
    @Column(name = "expires_at")
    private LocalDateTime expiresAt;             // Expiration time
    
    @Column(name = "updated_at", nullable = false)
    private LocalDateTime updatedAt;             // Last updated
    
    @Version
    private Long version;                        // Optimistic locking
}
```

#### MerchantEntity

Merchant account and configuration.

```java
@Entity
@Table(name = "merchants", uniqueConstraints = {
    @UniqueConstraint(columnNames = "email"),
    @UniqueConstraint(columnNames = "api_key")
})
public class MerchantEntity {
    @Id
    private String id;                       // UUID
    
    @Column(nullable = false, length = 255)
    private String name;                     // Business name
    
    @Column(nullable = false, unique = true, length = 255)
    private String email;                    // Contact email
    
    @Column(nullable = false, unique = true, columnDefinition = "CHAR(32)")
    private String apiKey;                   // API authentication key (encrypted)
    
    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private MerchantStatus status;           // ACTIVE, INACTIVE, SUSPENDED
    
    @Column(name = "webhook_url", length = 2048)
    private String webhookUrl;               // Webhook endpoint
    
    @Column(name = "webhook_secret", columnDefinition = "TEXT")
    private String webhookSecret;            // Webhook signature secret
    
    @Column(name = "test_mode", nullable = false)
    private Boolean testMode;                // Test/production mode
    
    @Column(name = "config", columnDefinition = "jsonb")
    private String config;                   // JSON configuration
    
    @OneToMany(mappedBy = "merchant", cascade = CascadeType.ALL)
    private List<TransactionEntity> transactions;
    
    @OneToMany(mappedBy = "merchant", cascade = CascadeType.ALL)
    private List<PaymentMethodEntity> paymentMethods;
    
    @Column(name = "created_at", nullable = false)
    private LocalDateTime createdAt;         // Created timestamp
    
    @Column(name = "updated_at", nullable = false)
    private LocalDateTime updatedAt;         // Updated timestamp
    
    @Column(name = "deleted_at")
    private LocalDateTime deletedAt;         // Soft delete timestamp
    
    @Version
    private Long version;                    // Optimistic locking
}
```

#### Enums

**TransactionStatus**
```
PENDING         - Awaiting processing
PROCESSING      - Currently being processed
COMPLETED       - Successfully processed
FAILED          - Processing failed
CANCELLED       - Cancelled by user/system
REFUNDED        - Fully refunded
PARTIALLY_REFUNDED - Partially refunded
DISPUTED        - Under dispute
SETTLED         - Settled/finalized
```

**PaymentMethodType**
```
CREDIT_CARD     - Credit card
DEBIT_CARD      - Debit card
BANK_TRANSFER   - Bank account transfer
DIGITAL_WALLET  - Digital wallet (Apple Pay, Google Pay, etc.)
```

**Currency**
```
USD, EUR, GBP, JPY, CAD, AUD, CHF, CNY, SEK, NOK, DKK, etc.
(Full list of ISO 4217 supported currencies)
```

**RefundReason**
```
CUSTOMER_REQUEST       - Customer requested refund
DUPLICATE_TRANSACTION  - Duplicate payment
MERCHANT_ERROR         - Merchant error
FRAUD_DETECTED         - Fraud detected
SERVICE_ERROR          - Service error
UNSATISFACTORY_SERVICE - Unsatisfactory service
```

---

## API Endpoints Reference

### Payment Operations

#### 1. Process Payment

```
POST /payments/process
Content-Type: application/json
X-API-Key: <api_key>

Request Body: PaymentRequest
Response: ApiResponse<PaymentResult>
Status Codes: 200 (success), 400 (invalid request), 401 (auth failed), 429 (rate limit)
```

#### 2. Refund Payment

```
POST /payments/{transactionId}/refund
Content-Type: application/json
X-API-Key: <api_key>

Query Parameters:
  - amount: Optional (BigDecimal) - Refund amount, null for full refund
  - reason: Required (String) - Refund reason code

Response: ApiResponse<PaymentResult>
Status Codes: 200 (success), 400 (invalid), 401 (auth failed), 404 (not found), 409 (conflict)
```

#### 3. Void Payment

```
POST /payments/{transactionId}/void
Content-Type: application/json
X-API-Key: <api_key>

Query Parameters:
  - reason: Required (String) - Void reason

Response: ApiResponse<PaymentResult>
Status Codes: 200 (success), 400 (invalid), 401 (auth failed), 404 (not found)
```

#### 4. Get Transaction

```
GET /payments/{transactionId}
X-API-Key: <api_key>

Response: ApiResponse<TransactionEntity>
Status Codes: 200 (success), 401 (auth failed), 404 (not found)
```

#### 5. List Transactions

```
GET /payments
X-API-Key: <api_key>

Query Parameters:
  - merchantId: Required (String)
  - page: Optional (Integer, default: 0) - Page number (0-indexed)
  - size: Optional (Integer, default: 20) - Page size
  - sort: Optional (String) - Sort field, e.g., "createdAt,desc"
  - status: Optional (Enum) - Filter by status
  - startDate: Optional (LocalDateTime) - Start date filter
  - endDate: Optional (LocalDateTime) - End date filter

Response: ApiResponse<Page<TransactionEntity>>
Status Codes: 200 (success), 400 (invalid), 401 (auth failed)
```

### Merchant Operations

#### 1. Get Merchant

```
GET /merchants/{merchantId}
X-API-Key: <api_key>

Response: ApiResponse<MerchantResponse>
Status Codes: 200 (success), 401 (auth failed), 404 (not found)
```

#### 2. Create Merchant

```
POST /merchants
Content-Type: application/json

Request Body: MerchantRequest
Response: ApiResponse<MerchantResponse>
Status Codes: 201 (created), 400 (invalid), 409 (conflict - email exists)
```

#### 3. Update Merchant

```
PUT /merchants/{merchantId}
Content-Type: application/json
X-API-Key: <api_key>

Request Body: MerchantRequest (partial update)
Response: ApiResponse<MerchantResponse>
Status Codes: 200 (success), 400 (invalid), 401 (auth failed), 404 (not found)
```

#### 4. Get Merchant Transactions

```
GET /merchants/{merchantId}/transactions
X-API-Key: <api_key>

Query Parameters:
  - page: Optional (Integer, default: 0)
  - size: Optional (Integer, default: 20)
  - sort: Optional (String)
  - status: Optional (Enum)

Response: ApiResponse<Page<TransactionEntity>>
Status Codes: 200 (success), 401 (auth failed), 404 (not found)
```

### Redis Management

#### 1. Get Cache Info

```
GET /redis/cache/info
X-API-Key: <api_key>

Response: ApiResponse<Map<String, Object>>
{
  "memory_usage": "10.5MB",
  "key_count": 5000,
  "eviction_policy": "allkeys-lru",
  "ttl_stats": {...}
}
Status Codes: 200 (success), 401 (auth failed), 500 (redis error)
```

#### 2. Clear Cache

```
DELETE /redis/cache/clear
X-API-Key: <api_key>

Response: ApiResponse<String>
Status Codes: 200 (success), 401 (auth failed), 500 (redis error)
```

#### 3. Get Rate Limit Status

```
GET /redis/ratelimit/status
X-API-Key: <api_key>

Response: ApiResponse<RateLimitInfo>
{
  "limit": 1000,
  "remaining": 950,
  "reset_time": "2024-11-08T15:00:00Z",
  "period_seconds": 3600
}
Status Codes: 200 (success), 401 (auth failed), 500 (redis error)
```

### Health & Monitoring

#### 1. Health Check

```
GET /actuator/health

Response: {
  "status": "UP",
  "components": {
    "db": {"status": "UP"},
    "redis": {"status": "UP"},
    "diskSpace": {"status": "UP"}
  }
}
Status Codes: 200 (UP), 503 (DOWN)
```

#### 2. API Documentation

```
GET /swagger-ui.html          - Interactive API documentation
GET /api-docs                 - OpenAPI JSON specification
```

---

## Request/Response Examples

### 1. Successful Credit Card Payment

**Request:**
```json
POST /api/v1/payments/process
X-API-Key: key_test_abc123
Content-Type: application/json

{
  "merchantId": "merchant-001",
  "amount": 150.00,
  "currency": "USD",
  "paymentMethodType": "CREDIT_CARD",
  "customerEmail": "customer@example.com",
  "customerName": "John Doe",
  "description": "Premium Subscription - Monthly",
  "billingAddress": {
    "street": "123 Main Street",
    "city": "New York",
    "state": "NY",
    "zipCode": "10001",
    "country": "US"
  },
  "creditCardDetails": {
    "cardholderName": "John Doe",
    "cardNumber": "4111111111111111",
    "expiryMonth": 12,
    "expiryYear": 2025,
    "cvv": "123"
  }
}
```

**Response:**
```json
HTTP/1.1 200 OK
Content-Type: application/json
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1699452000

{
  "status": "success",
  "message": "Payment processed successfully",
  "data": {
    "transactionId": "txn_20241108_a1b2c3d4",
    "merchantId": "merchant-001",
    "status": "COMPLETED",
    "amount": 150.00,
    "currency": "USD",
    "authorizationCode": "AUTH123456789",
    "processorTransactionId": "proc_stripe_ch_1Ov5Cp1234567890",
    "customerEmail": "customer@example.com",
    "customerName": "John Doe",
    "timestamp": "2024-11-08T10:30:45Z",
    "success": true
  },
  "timestamp": "2024-11-08T10:30:45Z"
}
```

### 2. Failed Payment - Insufficient Funds

**Request:**
```json
POST /api/v1/payments/process
X-API-Key: key_test_abc123
Content-Type: application/json

{
  "merchantId": "merchant-001",
  "amount": 5000.00,
  "currency": "USD",
  "paymentMethodType": "CREDIT_CARD",
  "customerEmail": "customer@example.com",
  "customerName": "John Doe",
  "creditCardDetails": {
    "cardholderName": "John Doe",
    "cardNumber": "4000000000000002",  // Test card: declined
    "expiryMonth": 12,
    "expiryYear": 2025,
    "cvv": "123"
  }
}
```

**Response:**
```json
HTTP/1.1 400 Bad Request
Content-Type: application/json
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 998
X-RateLimit-Reset: 1699452000

{
  "status": "error",
  "message": "Payment processing failed",
  "errorCode": "CARD_DECLINED",
  "data": {
    "transactionId": "txn_20241108_x9y8z7w6",
    "merchantId": "merchant-001",
    "status": "FAILED",
    "amount": 5000.00,
    "currency": "USD",
    "errorCode": "CARD_DECLINED",
    "errorMessage": "Card was declined by the issuing bank (insufficient funds)",
    "timestamp": "2024-11-08T10:35:22Z",
    "success": false
  },
  "timestamp": "2024-11-08T10:35:22Z"
}
```

### 3. Rate Limit Exceeded

**Request:**
```json
POST /api/v1/payments/process
X-API-Key: key_test_abc123  # Exceeded rate limit
```

**Response:**
```json
HTTP/1.1 429 Too Many Requests
Content-Type: application/json
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1699455600

{
  "status": "error",
  "message": "Too many requests",
  "errorCode": "RATE_LIMIT_EXCEEDED",
  "data": null,
  "timestamp": "2024-11-08T11:45:30Z"
}
```

### 4. Partial Refund

**Request:**
```json
POST /api/v1/payments/txn_20241108_a1b2c3d4/refund?reason=CUSTOMER_REQUEST&amount=50.00
X-API-Key: key_test_abc123
Content-Type: application/json
```

**Response:**
```json
HTTP/1.1 200 OK
Content-Type: application/json

{
  "status": "success",
  "message": "Refund processed successfully",
  "data": {
    "transactionId": "txn_20241108_a1b2c3d4",
    "status": "PARTIALLY_REFUNDED",
    "amount": 150.00,
    "refundedAmount": 50.00,
    "remainingAmount": 100.00,
    "refund": {
      "refundId": "ref_20241108_r5s6t7u8",
      "amount": 50.00,
      "status": "COMPLETED",
      "reason": "CUSTOMER_REQUEST",
      "processorRefundId": "proc_stripe_re_1Ov5Cp1234567890",
      "createdAt": "2024-11-08T11:00:00Z",
      "completedAt": "2024-11-08T11:00:15Z"
    },
    "timestamp": "2024-11-08T11:00:15Z"
  },
  "timestamp": "2024-11-08T11:00:15Z"
}
```

### 5. List Transactions with Pagination

**Request:**
```
GET /api/v1/payments?merchantId=merchant-001&page=0&size=20&sort=createdAt,desc&status=COMPLETED
X-API-Key: key_test_abc123
```

**Response:**
```json
HTTP/1.1 200 OK
Content-Type: application/json

{
  "status": "success",
  "message": "Transactions retrieved successfully",
  "data": {
    "content": [
      {
        "id": "txn_20241108_a1b2c3d4",
        "merchantId": "merchant-001",
        "status": "COMPLETED",
        "amount": 150.00,
        "currency": "USD",
        "authorizationCode": "AUTH123456789",
        "customerEmail": "customer@example.com",
        "createdAt": "2024-11-08T10:30:45Z",
        "processedAt": "2024-11-08T10:30:55Z"
      },
      {
        "id": "txn_20241107_p1q2r3s4",
        "merchantId": "merchant-001",
        "status": "COMPLETED",
        "amount": 99.99,
        "currency": "USD",
        "authorizationCode": "AUTH987654321",
        "customerEmail": "another@example.com",
        "createdAt": "2024-11-07T15:22:10Z",
        "processedAt": "2024-11-07T15:22:20Z"
      }
    ],
    "totalElements": 156,
    "totalPages": 8,
    "number": 0,
    "size": 20,
    "numberOfElements": 20,
    "first": true,
    "last": false,
    "empty": false
  },
  "timestamp": "2024-11-08T11:05:00Z"
}
```

---

## Error Codes

### Application-Level Error Codes

| Code | HTTP Status | Description | Recovery |
|------|-------------|-------------|----------|
| INVALID_MERCHANT | 400 | Merchant not found or inactive | Verify merchant ID and API key |
| VALIDATION_ERROR | 400 | Invalid request data | Check request format and required fields |
| BUSINESS_RULE_ERROR | 400 | Business logic validation failed | Check transaction limits and rules |
| MERCHANT_AUTH_ERROR | 403 | Merchant not authorized for operation | Verify merchant permissions |
| RATE_LIMIT_EXCEEDED | 429 | Rate limit exceeded | Wait for rate limit window to reset |
| AUTHENTICATION_FAILED | 401 | API key invalid or missing | Verify API key |
| AUTHORIZATION_FAILED | 403 | Insufficient permissions | Request access from merchant admin |
| CARD_DECLINED | 400 | Card was declined | Retry with different card or contact issuer |
| CARD_EXPIRED | 400 | Card has expired | Use valid card |
| INVALID_CVV | 400 | CVV is invalid | Verify CVV |
| INSUFFICIENT_FUNDS | 400 | Insufficient funds available | Use different payment method |
| TRANSACTION_NOT_FOUND | 404 | Transaction not found | Verify transaction ID |
| REFUND_NOT_ALLOWED | 409 | Transaction cannot be refunded | Check transaction status |
| DUPLICATE_REFERENCE | 409 | Reference ID already exists | Use unique reference ID |
| PROCESSING_ERROR | 500 | Internal processing error | Retry operation |
| DATABASE_ERROR | 500 | Database operation failed | Retry operation |
| REDIS_ERROR | 500 | Cache/rate limit service error | Retry operation |
| EXTERNAL_SERVICE_ERROR | 500 | Payment processor unavailable | Retry operation |
| INTERNAL_SERVER_ERROR | 500 | Unexpected server error | Contact support |

### HTTP Status Codes

| Code | Meaning | When Used |
|------|---------|-----------|
| 200 | OK | Request successful |
| 201 | Created | New resource created (merchant) |
| 400 | Bad Request | Invalid request data or business logic error |
| 401 | Unauthorized | Authentication failed (invalid API key) |
| 403 | Forbidden | Authorization failed (insufficient permissions) |
| 404 | Not Found | Resource not found (transaction not found) |
| 409 | Conflict | Data conflict (duplicate reference, invalid state transition) |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Unexpected server error |
| 503 | Service Unavailable | Service temporarily unavailable |

---

## Conclusion

This data and API reference provides comprehensive information about:

- **Domain Models:** DTOs used for requests and responses
- **Database Entities:** Persistent storage structure and relationships
- **API Endpoints:** Complete REST API reference with parameters and responses
- **Examples:** Real-world request/response scenarios
- **Error Handling:** Comprehensive error codes and meanings

For interactive API documentation, visit `/api/v1/swagger-ui.html` after starting the application.
