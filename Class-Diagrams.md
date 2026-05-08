```mermaid
classDiagram
    %% CORE DATABASE MODELS (Exposed Tables)
    class Users {
        +Int id
        +String email
        +String firstName
        +String lastName
        +UserRole role
        +String staffId
    }

    class Product {
        +Int id
        +String name
        +Float price
        +Int stockLevel
        +Boolean soldByWeight
        +String barcode
    }

    class Order {
        +Int id
        +Int userId
        +Float totalCost
        +OrderStatus status
        +DateTime orderTime
        +DateTime deliveryWindowStart
    }

    class OrderItem {
        +Int id
        +Int productID
        +Int orderId
        +Float priceAtOrder
        +Int quantity
    }

    class Cart {
        +Int id
        +Int userId
        +Float totalCost
    }

    class CartItem {
        +Int id
        +Int productId
        +Int cartId
        +Int quantity
    }

    class Picklist {
        +Int id
        +Int pickerId
        +Int quantity
        +DateTime timeStart
        +DateTime timeEnd
    }

    class PickItem {
        +Int id
        +Int productId
        +Int picklistId
        +Int orderId
        +Int crateId
        +Int quantity
        +Int qtyPicked
    }

    class Crate {
        +Int id
        +String barcode
        +Int orderId
    }

    %% CONTROLLERS & REPOSITORIES (Kotlin Objects / Singletons)
    class CartRepository {
        <<Singleton>>
        +getBasketForUser(userId: Int)
        +addItemToBasket(userId: Int, productId: Int, quantity: Int)
        +updateCartItemQuantity()
        +clearBasket()
    }

    class CheckoutRepository {
        <<Singleton>>
        +getDeliveryWindows()
        +placeOrder(userId: Int, request: PlaceOrderRequest)
    }

    class PicklistController {
        <<Singleton>>
        +generatePicklists()
        +claimPicklist()
        +bindCrates()
        +getNextItemToPick()
        +confirmPickItem()
    }

    class ManagementAnalyticsRepository {
        <<Singleton>>
        +getDashboard(filters: ManagerDashboardFilters)
    }
    
    class ProductRepository {
        <<Singleton>>
        +getAllProducts()
        +createProduct()
        +updateProduct()
    }
    
    class CustomerAuthController {
        <<Singleton>>
        +registerNewUser()
        +verifyCustomerLogin()
    }

    %% RELATIONSHIPS
    Users "1" --> "0..*" Order : places
    Users "1" --> "1" Cart : owns
    Order "1" --> "1..*" OrderItem : contains
    Cart "1" --> "0..*" CartItem : contains
    Product "1" --> "0..*" OrderItem : added to
    Product "1" --> "0..*" CartItem : added to
    Product "1" --> "0..*" PickItem : needs picking

    PicklistController --> Picklist : manages
    CartRepository --> Cart : manages
    CheckoutRepository --> Order : creates
    Picklist "1" --> "1..*" PickItem : contains
    PickItem "0..*" --> "1" Crate : placed in
    Order "1" --> "1..*" PickItem : fulfilled by
```