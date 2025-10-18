# MikeTeaMS
java项目大作业-奶茶外卖系统
## 类图
### 1.Admin
```mermaid
classDiagram
	class AdminController {
		-AdminService adminService
		+login(String adminName,String password)
		+auditMerchant(Integer merchantId,String status)
		+auditRider(Integer riderId,String status)
		+getAdminInfo(Integer adminId)
	}
	class AdminMapper {
	    <<interface>>
	    
    }
    class AdminService {
		<<interface>>
		
	}
	class AdminServiceImpl {
		
	}
	class MerchantMapper {
	    <<interface>>
	    
    }
    class RiderMapper {
	    <<interface>>
	    
    }
	AdminServiceImpl --> AdminMapper
	AdminServiceImpl --> MerchantMapper
	AdminServiceImpl --> RiderMapper
	AdminController --> AdminService
	AdminServiceImpl ..|> AdminService
```
### 2.Cart

```mermaid
classDiagram
class CartController {
		-CartService cartService
		+addToCart(Cart cart)
		+updateCartQuantity(Integer cartId,Integer quantity)
		+deleteCartItem(Integer cartId)
		+getCartByUser(Integer userId)
		+clearCart(Integer userId)
	}
	class CartMapper {
	    <<interface>>
	    
    }
    class CartService {
		<<interface>>
		
	}
	class CartServiceImpl {
		
	}
	class ProductMapper {
	    <<interface>>
	    
    }
	CartServiceImpl --> CartMapper
	CartServiceImpl --> ProductMapper
	CartController --> CartService
	CartServiceImpl ..|> CartService
```
### 3.Category
```mermaid
classDiagram
	class CategoryController {
		-CategoryService categoryService
		+addCategory(Category category)
		+updateCategory(Category category)
		+getCategoryInfo(Integer id)
		+getEnableCategory()
		+updateCategoryStatus(Integer id,Integer status)
	}
	class CategoryMapper {
	    <<interface>>
	    
    }
    class CategoryService {
		<<interface>>
		
	}
	class CategoryServiceImpl {
		
	}
	CategoryServiceImpl --> CategoryMapper
	CategoryController --> CategoryService
	CategoryServiceImpl ..|> CategoryService
```
### 4.Merchant
```mermaid
classDiagram
	class MerchantController {
		-MerchantService merchantService
		+login(String merchantName,String password)
		+register(Merchant merchant)
		+getMerchantInfo(Integer merchantId)
		+updateMerchant(Merchant merchant)
		+getMerchantByStatus(String status)
	}
	class MerchantMapper {
	    <<interface>>
	    
    }
    class MerchantService {
		<<interface>>
		
	}
	class MerchantServiceImpl {
		
	}
	MerchantServiceImpl --> MerchantMapper
	MerchantController --> MerchantService
	MerchantServiceImpl ..|> MerchantService
```
### 5.Order
```mermaid
classDiagram
	class OrderController {
		-OrderService orderService
		+createOrder(Order order,List<Integer> productIds,List<Integer> quantities)
		+updateOrderStatus(Integer orderId,String status)
		+assignRider(Integer orderId,Integer riderId)
		+getOrderInfo(Integer orderId)
		+getOrderByUser(Integer userId)
		+getOrderByMerchant(Integer merchantId,String Status)
		+getOrderByRider(Integer riderId,String status)
	}
	class OrderMapper {
	    <<interface>>
	    
    }
    class OrderService {
		<<interface>>
		
	}
	class OrderServiceImpl {
		
	}
	OrderServiceImpl --> OrderMapper
	OrderServiceImpl --> OrderDetailMapper
	OrderServiceImpl --> ProductMapper
	OrderServiceImpl --> RiderMapper
	OrderController --> OrderService
	OrderServiceImpl ..|> OrderService
```
### 6.OrderDetail
```mermaid
classDiagram
	class OrderDetailController {
		-OrderDetailService orderDetailService
		+batchAddOrderDetail(List<OrderDetail> orderDetails)
		getOrderDetailByOrder(Integer orderId)
	}
	class OrderDetailMapper {
	    <<interface>>
	    
    }
    class OrderDetailService {
		<<interface>>
		
	}
	class OrderDetailServiceImpl {
		
	}
	OrderDetailServiceImpl --> OrderDetailMapper
	OrderDetailController --> OrderDetailService
	OrderDetailServiceImpl ..|> OrderDetailService
```
### 7.Product
```mermaid
classDiagram
	class ProductController {
		-ProductService productService
		+addProduct(Product product)
		+updateProduct(Product product)
		+getProductInfo(Integer productId)
		+getProductByMerchant(Integer merchantId,String status)
		+reduceStock(Integer productId,Integer quantity)
		+updateProductStatus(Integer productId,String status)
	}
	class ProductMapper {
	    <<interface>>
	    
    }
    class ProductService {
		<<interface>>
		
	}
	class ProductServiceImpl {
		
	}
	ProductServiceImpl --> ProductMapper
	ProductController --> ProductService
	ProductServiceImpl ..|> ProductService
```
### 8.Review
```mermaid
classDiagram
	class ReviewController {
		-ReviewService reviewService
		+addReview(Review review)
		+getReviewByOrder(Integer orderId)
		+getReviewByMerchant(Integer merchantId)
		+getReviewByRider(Integer riderId)
	}
	class ReviewMapper {
	    <<interface>>
	    
    }
    class ReviewService {
		<<interface>>
		
	}
	class ReviewServiceImpl {
		
	}
	class OrderMapper {
	    <<interface>>
	    
    }
	ReviewServiceImpl --> ReviewMapper
	ReviewServiceImpl --> OrderMapper
	ReviewController --> ReviewService
	ReviewServiceImpl ..|> ReviewService
```
### 9.Rider
```mermaid
classDiagram
	class RiderController {
		-RiderService riderService
		+login(String riderName,String password)
		+register(Rider rider)
		+getRiderInfo(Integer riderId)
		+updateRiderStatus(nteger riderId,String status)
		+getFreeRider()
	}
	class RiderMapper {
	    <<interface>>
	    
    }
    class RiderService {
		<<interface>>
		
	}
	class RiderServiceImpl {
		
	}
	RiderServiceImpl --> RiderMapper
	RiderController --> RiderService
	RiderServiceImpl ..|> RiderService
```
### 10.User
```mermaid
classDiagram
	class UserController {
		-UserService userService
		+login(User user)
		+register(User user)
		+getUserInfo(Integer userId)
	}
	class UserMapper {
	    <<interface>>
	    
    }
    class UserService {
		<<interface>>
		
	}
	class UserServiceImpl {
		
	}
	UserServiceImpl --> UserMapper
	UserController --> UserService
	UserServiceImpl ..|> UserService
```
