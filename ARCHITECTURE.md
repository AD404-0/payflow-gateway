# PayFlow Gateway - Architecture Documentation

## Table of Contents

1. [Overview](#overview)
2. [System Architecture](#system-architecture)
3. [Directory Structure](#directory-structure)
4. [Core Components](#core-components)
5. [Architectural Patterns](#architectural-patterns)
6. [Data Flow](#data-flow)
7. [Dependencies & Technology Stack](#dependencies--technology-stack)
8. [Security Architecture](#security-architecture)
9. [Database Design](#database-design)
10. [Deployment Architecture](#deployment-architecture)

---

## Overview

**PayFlow Gateway** is an enterprise-grade payment processing gateway built with Spring Boot 3.5.5 and Java 21. It provides a secure, scalable, and extensible platform for handling multiple payment methods with advanced security, rate limiting, and real-time transaction management.

### Key Design Principles

- **Package-by-Feature**: Code is organized by domain features rather than technical layers
- **Design Patterns**: Implements multiple industry-standard patterns (Factory, Strategy, State, Command, Observer)
- **Multi-Tenant Support**: Supports multiple merchants with isolated transaction processing
- **Security-First**: Built-in authentication, authorization, rate limiting, and encryption
- **Event-Driven**: Uses an observer pattern for real-time notifications
- **Scalable**: Redis-backed caching and rate limiting for high-throughput scenarios

---

## System Architecture

### High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                        REST API Layer                           │
│  (PaymentController, MerchantController, RedisManagementCtrl)   │
└──────────────────────────────────┬──────────────────────────────┘
                                   │
┌──────────────────────────────────▼──────────────────────────────┐
│                    Security Layer                               │
│  (ApiKeyAuth, JWT, Rate Limiting, Audit Logging)                │
└──────────────────────────────────┬──────────────────────────────┘
                                   │
┌──────────────────────────────────▼──────────────────────────────┐
│                 Business Logic (Service Layer)                   │
│  (PaymentService, MerchantService, ValidationService)           │
└──┬──────────────┬──────────────┬──────────────┬─────────────────┘
   │              │              │              │
   │              │              │              │
┌──▼──┐     ┌──────▼────┐  ┌────▼──┐  ┌───────▼────────┐
│State│     │Command    │  │Factory│  │Event Publisher │
│Mgmt │     │Invoker    │  │Pattern│  │(Observer)      │
└──┬──┘     └──────┬────┘  └────┬──┘  └───────┬────────┘
   │              │             │             │
   │              │       ┌─────▼──────────┐  │
   │              │       │  Processors    │  │
   │              │       │  (Strategy)    │  │
   │              │       │  - Credit Card │  │
   │              │       │  - Bank Trans  │  │
   │              │       │  - Digital Wlt │  │
   │              │       └─────────────────┘  │
   │              │                            │
│  └──────────────▼──────────────┬─────────────┘
│                                │
└────────────────────┬───────────┴──────────────────────┐
                     │                                  │
            ┌────────▼──────────┐          ┌────────────▼────┐
            │  Data Access Layer │          │  Notification   │
            │  (JPA Repositories)│          │  Layer          │
            │  - Transaction     │          │  - Webhooks     │
            │  - Merchant        │          │  - Email        │
            │  - Settlement      │          │  - Listeners    │
            └────────┬───────────┘          └─────────────────┘
                     │
            ┌────────▼──────────────────────┐
            │    Infrastructure Layer        │
            │  ┌──────┐   ┌──────────────┐  │
            │  │Postgres  │  Redis Cache │  │
            │  │Database  │  & Rate Limit│  │
            │  └──────┘   └──────────────┘  │
            └────────────────────────────────┘
```

---

## Directory Structure

### Complete Project Layout

```
payflow-gateway/
├── src/
│   ├── main/
│   │   ├── java/com/payflow/gateway/
│   │   │   ├── PayFlowGatewayApplication.java          # Spring Boot entry point
│   │   │   │
│   │   │   ├── command/                                 # Command Pattern - Payment Operations
│   │   │   │   ├── PaymentCommand.java                 # Interface for all commands
│   │   │   │   ├── AbstractPaymentCommand.java         # Base implementation
│   │   │   │   ├── ChargeCommand.java                  # Process charge/payment
│   │   │   │   ├── RefundCommand.java                  # Process refund
│   │   │   │   ├── VoidCommand.java                    # Void/cancel transaction
│   │   │   │   ├── PaymentCommandInvoker.java          # Executes commands with tracking
│   │   │   │   └── CommandResult.java                  # Command execution result
│   │   │   │
│   │   │   ├── config/                                  # Spring Configuration Classes
│   │   │   │   └── RedisConfig.java                    # Redis template & connection
│   │   │   │
│   │   │   ├── controller/                              # REST API Endpoints (MVC Layer)
│   │   │   │   ├── PaymentController.java              # Payment operations (charge, refund, void)
│   │   │   │   ├── MerchantController.java             # Merchant management
│   │   │   │   ├── RedisManagementController.java      # Cache/rate limit admin
│   │   │   │   └── ApiResponse.java                    # Standardized API response wrapper
│   │   │   │
│   │   │   ├── domain/                                  # Domain Models & Business Logic
│   │   │   │   ├── model/
│   │   │   │   │   ├── PaymentRequest.java             # Request DTO with payment details
│   │   │   │   │   ├── PaymentResult.java              # Response DTO with result data
│   │   │   │   │   ├── CreditCardDetails.java          # Credit/debit card information
│   │   │   │   │   ├── BankTransferDetails.java        # Bank account details
│   │   │   │   │   ├── DigitalWalletDetails.java       # Wallet payment details
│   │   │   │   │   ├── BillingAddress.java             # Address model
│   │   │   │   │   └── PaymentMethodDetails.java       # Base payment method interface
│   │   │   │   │
│   │   │   │   └── enums/
│   │   │   │       ├── PaymentMethodType.java          # CREDIT_CARD, DEBIT_CARD, BANK_TRANSFER, DIGITAL_WALLET
│   │   │   │       ├── TransactionStatus.java          # PENDING, PROCESSING, COMPLETED, FAILED, REFUNDED, DISPUTED, etc.
│   │   │   │       └── Currency.java                   # Supported currencies (USD, EUR, GBP, etc.)
│   │   │   │
│   │   │   ├── entity/                                  # JPA Entities (Database Models)
│   │   │   │   ├── TransactionEntity.java              # Payment transaction record
│   │   │   │   ├── MerchantEntity.java                 # Merchant account & config
│   │   │   │   ├── PaymentMethodEntity.java            # Saved payment methods
│   │   │   │   ├── RefundEntity.java                   # Refund transaction records
│   │   │   │   ├── SettlementEntity.java               # Settlement & payout records
│   │   │   │   ├── TransactionEventEntity.java         # Transaction event audit trail
│   │   │   │   └── BillingAddressEntity.java           # Address records
│   │   │   │
│   │   │   ├── factory/                                 # Factory Pattern - Payment Processor Creation
│   │   │   │   └── PaymentProcessorFactory.java        # Creates appropriate processor for payment type
│   │   │   │
│   │   │   ├── notification/                            # Observer Pattern - Event Publishing
│   │   │   │   ├── PaymentEvent.java                   # Event data model
│   │   │   │   ├── PaymentEventListener.java           # Listener interface
│   │   │   │   ├── PaymentEventPublisher.java          # Event publisher (central hub)
│   │   │   │   ├── WebhookNotificationListener.java    # Webhook notifications
│   │   │   │   └── EmailNotificationListener.java      # Email notifications
│   │   │   │
│   │   │   ├── processor/                               # Strategy Pattern - Payment Processing
│   │   │   │   ├── PaymentProcessor.java               # Abstract base for all processors
│   │   │   │   ├── CreditCardProcessor.java            # Credit/debit card handling
│   │   │   │   ├── BankTransferProcessor.java          # Bank transfer processing
│   │   │   │   ├── DigitalWalletProcessor.java         # Digital wallet processing
│   │   │   │   └── PaymentProcessor.java               # Interface contract
│   │   │   │
│   │   │   ├── repository/                              # Data Access Layer (JPA)
│   │   │   │   ├── TransactionRepository.java          # Query transactions with advanced filters
│   │   │   │   └── MerchantRepository.java             # Merchant data access
│   │   │   │
│   │   │   ├── security/                                # Security & Authentication
│   │   │   │   ├── SecurityConfiguration.java          # Spring Security setup
│   │   │   │   ├── ApiKeyAuthenticationFilter.java     # API key extraction & validation
│   │   │   │   ├── ApiKeyAuthenticationService.java    # API key authentication logic
│   │   │   │   ├── JwtService.java                     # JWT token generation & validation
│   │   │   │   ├── AuditLoggingService.java            # Audit trail logging
│   │   │   │   └── RateLimitInfo.java                  # Rate limit metadata
│   │   │   │
│   │   │   ├── service/                                 # Business Logic Layer
│   │   │   │   ├── PaymentService.java                 # Core payment orchestration
│   │   │   │   ├── MerchantService.java                # Merchant operations
│   │   │   │   ├── PaymentValidator.java               # Validation rules
│   │   │   │   ├── EncryptionService.java              # Encryption/decryption utilities
│   │   │   │   ├── RedisCacheService.java              # Cache operations
│   │   │   │   └── RedisRateLimitService.java          # Rate limit enforcement
│   │   │   │
│   │   │   ├── state/                                   # State Pattern - Transaction Lifecycle
│   │   │   │   ├── TransactionState.java               # State interface
│   │   │   │   ├── AbstractTransactionState.java       # Abstract base state
│   │   │   │   ├── TransactionContext.java             # State machine context
│   │   │   │   ├── PendingState.java                   # Pending state implementation
│   │   │   │   ├── ProcessingState.java                # Processing state
│   │   │   │   ├── CompletedState.java                 # Completed state
│   │   │   │   ├── FailedState.java                    # Failed state
│   │   │   │   ├── CancelledState.java                 # Cancelled state
│   │   │   │   ├── RefundedState.java                  # Refunded state
│   │   │   │   ├── PartiallyRefundedState.java         # Partially refunded state
│   │   │   │   ├── DisputedState.java                  # Disputed state
│   │   │   │   ├── SettledState.java                   # Settled state
│   │   │   │   └── StateTransitionResult.java          # Transition result model
│   │   │   │
│   │   │   └── demo/                                    # Demo & Sample Data
│   │   │       └── DemoDataRunner.java                 # Initializes sample merchants & data
│   │   │
│   │   └── resources/
│   │       └── application.properties.template          # Configuration template
│   │
│   └── test/
│       └── java/com/payflow/gateway/
│           └── [Test classes organized by feature]
│
├── docker/                                               # Docker initialization scripts
│   └── init-scripts/                                     # Database initialization
│
├── pom.xml                                               # Maven dependencies
├── docker-compose.yml                                    # Docker Compose services
├── mvnw & mvnw.cmd                                       # Maven wrapper
├── README.md                                             # Quick start guide
├── SECURITY-SETUP.md                                     # Security configuration
├── ARCHITECTURE.md                                       # This file
└── .gitignore                                            # Git exclusions
```

---

## Core Components

### 1. **Controllers (REST API Layer)**

**Location:** `controller/`

Controllers expose REST endpoints for payment operations and merchant management.

#### PaymentController
- `POST /payments/process` - Process a new payment
- `POST /payments/{id}/refund` - Refund a transaction
- `POST /payments/{id}/void` - Void/cancel a transaction
- `GET /payments` - List transactions (with filtering)
- `GET /payments/{id}` - Get transaction details

#### MerchantController
- `GET /merchants/{id}` - Get merchant details
- `POST /merchants` - Register new merchant
- `PUT /merchants/{id}` - Update merchant configuration
- `GET /merchants/{id}/transactions` - Get merchant transactions

#### RedisManagementController
- Cache management endpoints
- Rate limit management endpoints
- Redis metrics and health

### 2. **Services (Business Logic Layer)**

**Location:** `service/`

Services contain the core business logic and orchestration.

#### PaymentService
Main orchestrator for payment processing. Integrates:
- Payment processors (Strategy pattern)
- Command invoker (Command pattern)
- Event publisher (Observer pattern)
- State management (State pattern)
- Transaction repository (Data access)

**Key Methods:**
- `processPayment(PaymentRequest)` - Main payment processing
- `refundPayment(String, BigDecimal)` - Handle refunds
- `voidPayment(String)` - Void transactions
- `getTransactionHistory(String, Pageable)` - Query transactions

#### MerchantService
- `isValidMerchant(String)` - Verify merchant status
- `getMerchant(String)` - Fetch merchant details
- `createMerchant(...)` - Register new merchant
- `updateMerchantConfig(...)` - Update settings

#### PaymentValidator
- `validate(PaymentRequest)` - Basic validation
- `validateBusinessRules(PaymentRequest)` - Business logic checks
- `validateMerchantAuthorization(String)` - Merchant permission checks

#### EncryptionService
- `encrypt(String)` - Encrypt sensitive data
- `decrypt(String)` - Decrypt data
- `generateToken(int)` - Generate secure tokens

#### RedisCacheService
- Caching for merchants and transactions
- TTL-based cache expiration

#### RedisRateLimitService
- Token bucket algorithm implementation
- Per-merchant rate limiting
- Configurable limits by operation type

### 3. **Processors (Strategy Pattern)**

**Location:** `processor/`

Abstract `PaymentProcessor` base class with implementations for each payment method:

#### PaymentProcessor (Abstract Base)
- Template method `processPayment()`
- Common validation and error handling
- Delegates specific processing to `doProcessPayment()`

#### CreditCardProcessor
- Handles CREDIT_CARD and DEBIT_CARD
- Card validation (Luhn algorithm, expiry)
- PCI compliance data handling

#### BankTransferProcessor
- Handles BANK_TRANSFER
- Bank routing and account validation
- ACH/wire transfer processing

#### DigitalWalletProcessor
- Handles DIGITAL_WALLET
- Platform-agnostic wallet processing
- Apple Pay, Google Pay compatibility

### 4. **Factory Pattern (Processor Selection)**

**Location:** `factory/PaymentProcessorFactory.java`

Selects appropriate processor based on payment method:
```java
PaymentProcessor processor = factory.getProcessor(request);
```

- Maps `PaymentMethodType` enum to processor instances
- Validates processor compatibility with request
- Provides capability introspection

### 5. **Command Pattern (Operation Execution)**

**Location:** `command/`

Encapsulates payment operations as commands:

#### PaymentCommand (Interface)
Abstract contract for all payment commands

#### ChargeCommand
- Executes payment processing
- Wraps processor execution
- Returns `CommandResult`

#### RefundCommand
- Executes refund operation
- Validates transaction state

#### VoidCommand
- Cancels pending/authorized transaction

#### PaymentCommandInvoker
- Executes commands
- Manages command history
- Provides retry mechanism
- Logs all operations

### 6. **State Pattern (Transaction Lifecycle)**

**Location:** `state/`

Models complete transaction state machine:

#### Transaction States
1. **PENDING** - Initial state, awaiting processing
2. **PROCESSING** - Currently being processed
3. **COMPLETED** - Successfully processed
4. **FAILED** - Processing failed
5. **CANCELLED** - Transaction cancelled
6. **REFUNDED** - Fully refunded
7. **PARTIALLY_REFUNDED** - Partially refunded
8. **DISPUTED** - Under dispute
9. **SETTLED** - Settled/finalized

#### TransactionContext
- Maintains current state
- Orchestrates state transitions
- Tracks transition history

#### State Transitions
```
PENDING → PROCESSING → COMPLETED → SETTLED
   ↓                         ↓
 FAILED                   REFUNDED/DISPUTED
   ↓                         ↓
CANCELLED              PARTIALLY_REFUNDED
```

### 7. **Observer Pattern (Event Publishing)**

**Location:** `notification/`

Event-driven notification system:

#### PaymentEventPublisher
- Central event hub
- Manages listener registration
- Publishes events asynchronously/synchronously
- Supports event filtering by type
- Prioritizes listeners

#### PaymentEvent
- Event metadata (ID, type, timestamp)
- Transaction details
- Event payload

#### PaymentEventListener
- Abstract contract for listeners
- Supports priority ordering
- Configurable sync/async processing
- Event type filtering

#### Implementations
- **WebhookNotificationListener** - HTTP callbacks to merchant webhook URL
- **EmailNotificationListener** - Email notifications to stakeholders

---

## Architectural Patterns

### 1. **Strategy Pattern** (Payment Processors)

**Problem:** Different payment methods require different processing logic.

**Solution:** 
- Abstract `PaymentProcessor` base class defines common interface
- Concrete implementations: `CreditCardProcessor`, `BankTransferProcessor`, `DigitalWalletProcessor`
- Runtime selection via `PaymentProcessorFactory`

**Benefits:**
- Easy to add new payment methods
- Encapsulates algorithm variations
- Testable in isolation

### 2. **Factory Pattern** (Processor Selection)

**Problem:** Need to create appropriate processor instance based on payment method.

**Solution:**
- `PaymentProcessorFactory` maps `PaymentMethodType` to processor instances
- Lazy initialization of processors
- Dynamic processor selection

**Benefits:**
- Decouples processor creation from usage
- Centralized processor management
- Easy to add new payment types

### 3. **Command Pattern** (Operation Execution)

**Problem:** Need to encapsulate payment operations, enable undo/redo, and maintain command history.

**Solution:**
- `PaymentCommand` interface for all operations
- `ChargeCommand`, `RefundCommand`, `VoidCommand` implementations
- `PaymentCommandInvoker` executes and tracks commands

**Benefits:**
- Decouples requestor from executor
- Enables command history/audit trail
- Supports undo/retry operations
- Easier testing and debugging

### 4. **State Pattern** (Transaction Lifecycle)

**Problem:** Transaction behavior varies based on current state; complex state transitions.

**Solution:**
- `TransactionState` interface defines state-specific behavior
- Concrete states: `PendingState`, `ProcessingState`, `CompletedState`, etc.
- `TransactionContext` manages state transitions and delegates operations

**Benefits:**
- Encapsulates state-specific logic
- Prevents invalid transitions
- Simplifies complex state machine
- State-specific behavior isolated in classes

### 5. **Observer Pattern** (Event Notifications)

**Problem:** Multiple systems need to react to payment events (webhooks, email, logging).

**Solution:**
- `PaymentEventPublisher` maintains list of `PaymentEventListener` subscribers
- Listeners register interest in event types
- Publishers notify listeners when events occur

**Benefits:**
- Loose coupling between components
- Easy to add/remove listeners
- Asynchronous processing support
- Event filtering by type

### 6. **Template Method Pattern** (Processor Base Class)

**Problem:** Payment processors share common validation/error handling but differ in processing logic.

**Solution:**
- Abstract `processPayment()` method defines processing steps
- Calls abstract `doProcessPayment()` for specific implementation
- Base class handles common concerns

**Benefits:**
- Code reuse for common logic
- Enforces consistent structure
- Child classes focus on specific logic

### 7. **Repository Pattern** (Data Access)**

**Problem:** Need abstraction for data access with complex queries.

**Solution:**
- `TransactionRepository` extends `JpaRepository`
- Custom query methods for business-specific queries
- Repositories injected into services

**Benefits:**
- Decouples business logic from database specifics
- Supports multiple database backends
- Testable with mock repositories

---

## Data Flow

### Payment Processing Flow

```
1. CLIENT REQUEST
   └─→ HTTP POST /payments/process with PaymentRequest

2. AUTHENTICATION & VALIDATION
   └─→ ApiKeyAuthenticationFilter (extracts API key)
   └─→ ApiKeyAuthenticationService (validates key)
   └─→ RateLimitService (checks rate limits)

3. CONTROLLER LAYER
   └─→ PaymentController.processPayment()
   └─→ Input validation & logging

4. SERVICE LAYER ORCHESTRATION
   └─→ PaymentService.processPayment()
       ├─→ Validate merchant exists
       ├─→ Create TransactionEntity (PENDING)
       ├─→ Initialize TransactionContext (State Machine)
       └─→ Proceed to Payment Processing

5. PROCESSOR SELECTION (FACTORY PATTERN)
   └─→ PaymentProcessorFactory.getProcessor(request)
   └─→ Maps PaymentMethodType → Processor Instance

6. COMMAND EXECUTION (COMMAND PATTERN)
   └─→ ChargeCommand created with request & processor
   └─→ PaymentCommandInvoker.executeCommand(chargeCommand)
   └─→ Invokes processor.processPayment(request)

7. PAYMENT PROCESSING (STRATEGY PATTERN)
   └─→ PaymentProcessor.processPayment()
       ├─→ Validate request (basic validation)
       ├─→ Validate business rules
       ├─→ Validate merchant authorization
       └─→ Specific processor handles payment
           (CreditCardProcessor.doProcessPayment()
            or BankTransferProcessor.doProcessPayment()
            or DigitalWalletProcessor.doProcessPayment())

8. STATE TRANSITION (STATE PATTERN)
   └─→ TransactionContext.complete() or fail()
   └─→ Updates transaction status (COMPLETED or FAILED)
   └─→ Records state change reason & timestamp

9. PERSISTENCE
   └─→ TransactionRepository.save(transactionEntity)
   └─→ Database stores transaction record

10. EVENT PUBLISHING (OBSERVER PATTERN)
    └─→ PaymentEventPublisher.publishEvent(PaymentEvent)
    └─→ Notifies all registered listeners:
        ├─→ WebhookNotificationListener (sends HTTP callback)
        ├─→ EmailNotificationListener (sends email)
        └─→ Other custom listeners

11. CACHING
    └─→ RedisCacheService caches transaction
    └─→ Cache key: "transaction:{transactionId}"
    └─→ TTL: Configurable

12. RESPONSE
    └─→ Returns PaymentResult with:
        ├─→ TransactionId
        ├─→ Status (SUCCESS/FAILURE)
        ├─→ AuthorizationCode (if successful)
        ├─→ ErrorCode & ErrorMessage (if failed)
        └─→ HTTP 200 OK or 400 Bad Request

13. AUDIT LOGGING
    └─→ AuditLoggingService records all operations
    └─→ Security events logged
    └─→ Sensitive data masked in logs
```

### Refund Flow

```
1. CLIENT REQUEST
   └─→ POST /payments/{transactionId}/refund

2. VALIDATION
   └─→ Fetch original transaction
   └─→ Verify transaction is refundable (COMPLETED/PARTIALLY_REFUNDED)
   └─→ Check refund amount vs remaining balance

3. STATE TRANSITION
   └─→ TransactionContext transitions to REFUNDED/PARTIALLY_REFUNDED

4. COMMAND EXECUTION
   └─→ RefundCommand executes
   └─→ Processor.refundPayment() called

5. EVENT PUBLISHING
   └─→ PAYMENT_REFUNDED event published
   └─→ Listeners notified (webhooks, email)

6. DATABASE UPDATE
   └─→ Original transaction updated with refund status
   └─→ RefundEntity created (if needed)
```

### Rate Limiting Flow

```
1. REQUEST ARRIVES
   └─→ ApiKeyAuthenticationFilter extracts API key

2. RATE LIMIT CHECK
   └─→ RedisRateLimitService.checkRateLimit(apiKey, operation)
   └─→ Redis key: "ratelimit:{apiKey}:{operation}"

3. TOKEN BUCKET ALGORITHM
   ├─→ If tokens available: Decrement and allow
   └─→ If depleted: Reject with 429 Too Many Requests

4. RESPONSE
   └─→ Include rate limit headers:
       ├─→ X-RateLimit-Limit
       ├─→ X-RateLimit-Remaining
       └─→ X-RateLimit-Reset
```

---

## Dependencies & Technology Stack

### Core Dependencies

| Dependency | Version | Purpose |
|-----------|---------|---------|
| Spring Boot | 3.5.5 | Framework foundation |
| Spring Data JPA | Latest | ORM and data access |
| Spring Security | Latest | Authentication/Authorization |
| Spring Cloud | 2024.0.0 | Cloud-native features |
| Spring Data Redis | Latest | Redis integration |
| PostgreSQL | 15 | Primary database |
| Redis | 7 | Caching & rate limiting |
| JJWT | 0.12.3 | JWT token handling |
| Springdoc OpenAPI | 2.2.0 | API documentation (Swagger) |
| Testcontainers | 1.19.7 | Integration testing |
| H2 Database | Latest | In-memory testing |

### Build & Deployment

- **Build Tool:** Maven with wrapper (mvnw)
- **Java Version:** 21 (LTS)
- **Container:** Docker Compose with PostgreSQL, Redis, PgAdmin
- **Testing Framework:** JUnit 5, Spring Test, Testcontainers

### External Integrations

- **Payment Processors:** Third-party APIs (abstracted in processor layer)
- **Webhook Providers:** HTTP callbacks for merchants
- **Email Service:** Email notifications (abstracted in listener)
- **PgAdmin:** Database administration UI (Docker service)

---

## Security Architecture

### Authentication & Authorization

#### API Key Authentication
- Clients include `X-API-Key` header
- `ApiKeyAuthenticationFilter` extracts key
- `ApiKeyAuthenticationService` validates against merchant records
- Per-merchant rate limits enforced

#### JWT Token Support
- `JwtService` generates JWT tokens
- Token includes merchant ID, permissions, expiration
- Stateless authentication for scalability
- 512-bit minimum secret (configurable)

#### Spring Security Integration
- `SecurityConfiguration` sets up security filters
- API key and JWT mechanisms integrated
- Request-level authorization checks
- CSRF protection enabled

### Encryption & Data Protection

#### EncryptionService
- Sensitive card data encrypted at rest
- Token-based generation for transaction IDs
- Decrypt operations for internal use only

#### PCI Compliance
- Card data never stored in plaintext
- Encrypted transmission (HTTPS in production)
- Minimal PCI scope through abstraction
- Sensitive data masked in logs

### Rate Limiting

#### Redis-Backed Rate Limiting
- Token bucket algorithm
- Per-merchant limits
- Per-operation type limits
- Configurable window and capacity

#### Enforcement Points
- `ApiKeyAuthenticationFilter` enforces before request processing
- Returns 429 Too Many Requests when exceeded
- Response includes rate limit metadata

### Audit Logging

#### AuditLoggingService
- Logs all security-relevant events
- Masks sensitive data (PAN, CVV, API keys)
- Includes timestamp, user, operation, result
- Enables forensic investigation
- Database-persisted audit trail

### Environment Variable Security
- All secrets stored in environment variables
- Never committed to version control
- `.env` file in `.gitignore`
- Configuration templates provided for setup

---

## Database Design

### Entity Relationships

```
MerchantEntity (1)
  ├── TransactionEntity (N) - One merchant has many transactions
  │    ├── PaymentMethodEntity (1) - Each transaction linked to payment method
  │    ├── RefundEntity (N) - Multiple refunds possible
  │    ├── SettlementEntity (N) - Settlement records
  │    ├── TransactionEventEntity (N) - Audit trail
  │    └── BillingAddressEntity (1) - Billing address
  │
  └── PaymentMethodEntity (N) - Merchant has saved payment methods

```

### Key Entities

#### MerchantEntity
- `id` (PK): Unique merchant identifier
- `name`: Merchant business name
- `email`: Contact email
- `status`: ACTIVE, INACTIVE, SUSPENDED
- `apiKey`: API authentication key
- `webhookUrl`: Webhook endpoint
- `webhookSecret`: HMAC secret for webhooks
- `testMode`: Boolean for test transactions
- `createdAt`, `updatedAt`: Timestamps
- `config`: JSON configuration

#### TransactionEntity
- `id` (PK): Transaction ID
- `merchantId` (FK): Associated merchant
- `referenceId`: Merchant's reference
- `status`: PENDING, PROCESSING, COMPLETED, FAILED, REFUNDED, DISPUTED, SETTLED
- `paymentMethodType`: CREDIT_CARD, BANK_TRANSFER, DIGITAL_WALLET
- `amount`: Transaction amount
- `currency`: Currency code
- `authorizationCode`: Auth code from processor
- `processorTransactionId`: External processor ID
- `errorCode`, `errorMessage`: Error details
- `paymentMethodId` (FK): Payment method used
- `billingAddressId` (FK): Billing address
- `customerEmail`: Customer email
- `customerName`: Customer name
- `description`: Transaction description
- `ipAddress`: Client IP for fraud detection
- `createdAt`, `processedAt`, `updatedAt`: Timestamps
- `expiresAt`: Expiration time for authorization holds

#### RefundEntity
- `id` (PK): Refund ID
- `transactionId` (FK): Original transaction
- `amount`: Refund amount
- `reason`: Refund reason code
- `status`: PENDING, COMPLETED, FAILED
- `processorRefundId`: External refund ID
- `createdAt`, `completedAt`: Timestamps

#### PaymentMethodEntity
- `id` (PK): Payment method ID
- `merchantId` (FK): Merchant owner
- `type`: CREDIT_CARD, BANK_TRANSFER, DIGITAL_WALLET
- `token`: Tokenized payment details
- `isDefault`: Is default method
- `isActive`: Is currently active
- `createdAt`, `updatedAt`: Timestamps
- `expiresAt`: Expiration time
- `lastFourDigits`: For display (card/account)

#### SettlementEntity
- `id` (PK): Settlement ID
- `merchantId` (FK): Merchant being settled
- `settlementDate`: Settlement date
- `totalTransactions`: Count of transactions
- `totalAmount`: Total settled amount
- `fees`: Processing fees
- `netAmount`: Amount after fees
- `status`: PENDING, COMPLETED, FAILED
- `processorSettlementId`: External ID

#### TransactionEventEntity
- `id` (PK): Event ID
- `transactionId` (FK): Transaction reference
- `eventType`: STATE_CHANGE, REFUND_REQUEST, ERROR, etc.
- `fromStatus`: Previous status
- `toStatus`: New status
- `reason`: Reason for event
- `metadata`: JSON metadata
- `createdAt`: Event timestamp

---

## Deployment Architecture

### Docker Compose Stack

```yaml
payflow-network (Docker Network)
├── payflow-postgres (PostgreSQL 15)
│   ├── Port: 5432 (configurable)
│   ├── Volume: postgres_data
│   ├── Health Check: pg_isready
│   └── Database: payflowdb (default)
│
├── payflow-redis (Redis 7)
│   ├── Port: 6379 (configurable)
│   ├── Volume: redis_data
│   ├── Auth: Password required
│   └── Health Check: redis-cli ping
│
├── payflow-pgadmin (PgAdmin 4)
│   ├── Port: 8081 (configurable)
│   ├── Volume: pgadmin_data
│   └── UI: http://localhost:8081
│
└── payflow-application (Spring Boot App)
    ├── Port: 8080
    ├── Context: /api/v1
    ├── Dependencies: postgres, redis (health checks)
    └── Health: /api/v1/actuator/health
```

### Configuration Management

#### Environment Variables
```bash
# Database
DB_USERNAME=payflow_user
DB_PASSWORD=<secure_password>
POSTGRES_USER=payflow_user
POSTGRES_PASSWORD=<secure_password>
POSTGRES_DB=payflowdb
POSTGRES_PORT=5432

# Redis
REDIS_PASSWORD=<secure_password>
REDIS_PORT=6379

# Security
JWT_SECRET=<512-bit_secure_key>
JWT_EXPIRATION=86400000 (24 hours)

# Admin Access
PGADMIN_EMAIL=admin@payflow.local
PGADMIN_PASSWORD=<secure_password>
PGADMIN_PORT=8081

# Application
SERVER_PORT=8080
SPRING_PROFILES_ACTIVE=production
```

#### Application Properties

Set in `src/main/resources/application.properties`:
- Database URL and connection pooling
- Redis host/port/password
- JPA/Hibernate configuration
- Logging levels
- API documentation paths

### Production Deployment Checklist

1. **Security**
   - Review `SECURITY-SETUP.md`
   - Generate new secrets/keys
   - Enable HTTPS/TLS
   - Configure firewall rules

2. **Database**
   - Configure backup strategy
   - Set up replication (optional)
   - Tune connection pool
   - Run database migrations

3. **Redis**
   - Set strong password
   - Enable persistence (RDB/AOF)
   - Configure replication (optional)
   - Monitor memory usage

4. **Monitoring**
   - Set up application logging
   - Configure metrics collection
   - Set up alerting
   - Monitor error rates

5. **Scaling**
   - Use load balancer for application instances
   - Shared database for multiple instances
   - Shared Redis for rate limiting/caching
   - Session affinity if needed

---

## Request/Response Cycle

### Successful Payment Request

**Request:**
```json
POST /api/v1/payments/process
X-API-Key: merchant-api-key-12345

{
  "merchantId": "merchant-001",
  "amount": 99.99,
  "currency": "USD",
  "paymentMethodType": "CREDIT_CARD",
  "customerEmail": "customer@example.com",
  "customerName": "John Doe",
  "billingAddress": {
    "street": "123 Main St",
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
  },
  "description": "Order #12345"
}
```

**Response (Success):**
```json
{
  "status": "success",
  "message": "Payment processed successfully",
  "data": {
    "transactionId": "txn_abc123def456",
    "merchantId": "merchant-001",
    "status": "COMPLETED",
    "amount": 99.99,
    "currency": "USD",
    "authorizationCode": "AUTH123456",
    "processorTransactionId": "proc_999888777",
    "timestamp": "2024-11-08T14:30:00Z"
  },
  "timestamp": "2024-11-08T14:30:00Z"
}
```

**Response (Failure):**
```json
{
  "status": "error",
  "message": "Payment processing failed",
  "errorCode": "CARD_DECLINED",
  "data": {
    "transactionId": "txn_xyz789",
    "merchantId": "merchant-001",
    "status": "FAILED",
    "amount": 99.99,
    "errorCode": "CARD_DECLINED",
    "errorMessage": "Card was declined by issuing bank",
    "timestamp": "2024-11-08T14:31:00Z"
  },
  "timestamp": "2024-11-08T14:31:00Z"
}
```

---

## Extension Points

### Adding a New Payment Method

1. **Create Domain Model:**
   - Extend `PaymentMethodDetails` in `domain/model/`
   - Add to `PaymentMethodType` enum

2. **Create Entity:**
   - Extend transaction/payment method entities as needed
   - Add to database schema

3. **Create Processor:**
   - Extend `PaymentProcessor` abstract class in `processor/`
   - Implement `doProcessPayment()`, `refundPayment()`, `voidPayment()`, `capturePayment()`

4. **Register Processor:**
   - Add to `PaymentProcessorFactory` constructor
   - Map in processor map

5. **Add Validation Rules:**
   - Extend `PaymentValidator` with new rules

6. **Test:**
   - Create processor unit tests
   - Create integration tests with `TransactionRepository`

### Adding a New Event Listener

1. **Create Listener Class:**
   - Implement `PaymentEventListener` interface
   - Implement `onPaymentEvent()` and `onError()`

2. **Register Listener:**
   - Instantiate in Spring configuration or controller
   - Call `PaymentEventPublisher.addListener(listener)`

3. **Handle Events:**
   - Filter events by type in `getSupportedEventTypes()`
   - Implement business logic in `onPaymentEvent()`

---

## Monitoring & Observability

### Built-in Endpoints

- **Health Check:** `GET /api/v1/actuator/health`
- **API Docs:** `GET /api/v1/swagger-ui.html`
- **OpenAPI Spec:** `GET /api/v1/api-docs`

### Logging

- **Application Logs:** DEBUG level for business logic
- **Security Logs:** DEBUG level for authentication
- **Audit Trail:** Database persisted in `TransactionEventEntity`
- **Sensitive Data:** Masked in all logs

### Metrics to Monitor

- Payment success/failure rate
- Average processing time per payment method
- Rate limit violations
- Authentication failures
- Cache hit/miss ratio
- Database connection pool usage
- Redis memory usage

---

## Conclusion

PayFlow Gateway provides a comprehensive, production-ready payment processing system with:

- **Clean Architecture:** Package-by-feature organization with clear separation of concerns
- **Design Patterns:** Implements best practices (Factory, Strategy, Command, State, Observer, Template Method)
- **Security:** Multi-layered security with authentication, authorization, encryption, and audit logging
- **Scalability:** Redis-backed caching and rate limiting for high-throughput scenarios
- **Extensibility:** Clear extension points for new payment methods and event listeners
- **Testability:** Dependency injection and abstract components enable comprehensive testing
- **Documentation:** Self-documenting code with Swagger/OpenAPI integration

The architecture supports both current requirements and future growth while maintaining code quality and maintainability.
