<!DOCTYPE html>
<html lang="en">
<head>
    <title>LuxeMart - Premium Shopping Experience</title>
    <link rel="stylesheet" href="style.css">
 
</head>
<body>
    <header>
        <div class="container">
            <nav>
                <a href="#" class="logo">
                    <i class="fas fa-gem"></i> LuxeMart
                </a>
                <ul class="nav-links">
                    <li><a href="#">Home</a></li>
                    <li><a href="#">Shop</a></li>
                    <li><a href="#">About</a></li>
                    <li><a href="#">Contact</a></li>
                    <li>
                        <a href="#" class="cart-icon" id="cart-icon">
                            <i class="fas fa-shopping-cart"></i>
                            <span class="cart-count">0</span>
                        </a>
                    </li>
                </ul>
            </nav>
        </div>
    </header>

    <section class="hero" id="hero">
        <div class="hero-content">
            <h1>Discover Premium Products</h1>
            <p>Experience luxury shopping with our exclusive collection of handpicked items from around the world.</p>
            <a href="#" class="btn">Shop Now</a>
        </div>
    </section>

    <section class="container">
        <h2 class="section-title">Featured Products</h2>
        <div class="products" id="products">
        </div>
    </section>

    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-col">
                    <h3>About Us</h3>
                    <p>LuxeMart brings you premium products with exceptional quality and style from around the world.</p>
                    <div class="social-links">
                        <a href="#"><i class="fab fa-facebook-f"></i></a>
                        <a href="#"><i class="fab fa-twitter"></i></a>
                        <a href="#"><i class="fab fa-instagram"></i></a>
                        <a href="#"><i class="fab fa-pinterest"></i></a>
                    </div>
                </div>
                <div class="footer-col">
                    <h3>Quick Links</h3>
                    <a href="#">Home</a>
                    <a href="#">Shop</a>
                    <a href="#">About</a>
                    <a href="#">Contact</a>
                </div>
                <div class="footer-col">
                    <h3>Customer Service</h3>
                    <a href="#">FAQs</a>
                    <a href="#">Shipping Policy</a>
                    <a href="#">Returns & Refunds</a>
                    <a href="#">Track Order</a>
                </div>
                <div class="footer-col">
                    <h3>Contact Us</h3>
                    <p><i class="fas fa-map-marker-alt"></i> 123 Luxury Ave, Style City</p>
                    <p><i class="fas fa-phone"></i> +1 234 567 890</p>
                    <p><i class="fas fa-envelope"></i> info@luxemart.com</p>
                </div>
            </div>
            <div class="copyright">
                <p>© 2023 LuxeMart. All Rights Reserved.</p>
            </div>
        </div>
    </footer>

    <div class="modal" id="cart-modal">
        <div class="modal-content">
            <div class="modal-header">
                <h3>Your Shopping Cart</h3>
                <button class="close-modal" id="close-modal">&times;</button>
            </div>
            <div class="cart-items" id="cart-items">
            </div>
            <div class="cart-summary">
                <div class="total">
                    <span>Total:</span>
                    <span id="cart-total">$0.00</span>
                </div>
                <button class="btn checkout-btn">Proceed to Checkout</button>
            </div>
        </div>
    </div>

    <script>
        const products = [
            {
                id: 1,
                title: "Smartphone",
                description: "Features a high-resolution touchscreen, internet connectivity, and an operating system that supports apps for communication, entertainment, productivity",
                price: 14999,
                image: "\\img\\smartphone.png"
            },
            {
                id: 2,
                title: "t-shirt",
                description: "Round neckline, short sleeves, and a relaxed fit, making it perfect for everyday wear",
                price: 399,
                image: "\\img\\t shirt.png"
            },
            {
                id: 3,
                title: "novel-fiction",
                description: "well-developed characters and engaging plots that explore themes such as love, adventure, mystery, or fantasy",
                price: 199,
                image: "\\img\\novel fiction.png"
            },
            {
                id: 4,
                title: "laptop",
                description: "Equipped with powerful processors, ample storage, and long-lasting batteries, laptops are ideal for work, study, entertainment, and creative tasks",
                price: 47999,
                image: "\\img\\laptop.png"
            },
            {
                id: 5,
                title: "jeans",
                description: "Durable and versatile, made from denim fabric. Known for their comfort and timeless style. Feature a fitted waistband, belt loops, and multiple pockets",
                price: 599,
                image: "\\img\\jeans.png"
            },
            {
                id: 6,
                title: "cookbook",
                description: "Includes step-by-step instructions, ingredient lists, preparation times, and photographs for inspiration. Focus on dietary preferences, and skill levels",
                price: 399.,
                image: "\\img\\cookbook.png"
            }
        ];
        const productsContainer = document.getElementById('products');
        const cartIcon = document.getElementById('cart-icon');
        const cartModal = document.getElementById('cart-modal');
        const closeModal = document.getElementById('close-modal');
        const cartItemsContainer = document.getElementById('cart-items');
        const cartTotal = document.getElementById('cart-total');
        const cartCount = document.querySelector('.cart-count');
        
        let cart = JSON.parse(localStorage.getItem('cart')) || [];
        function renderProducts() {
            productsContainer.innerHTML = '';
            products.forEach(product => {
                const productEl = document.createElement('div');
                productEl.classList.add('product-card');
                productEl.innerHTML = `
                    <img src="${product.image}" alt="${product.title}" class="product-img">
                    <div class="product-info">
                        <h3 class="product-title">${product.title}</h3>
                        <p class="product-desc">${product.description}</p>
                        <div class="product-price">
                            <span class="price">$${product.price.toFixed(2)}</span>
                            <button class="add-to-cart" data-id="${product.id}">Add to Cart</button>
                        </div>
                    </div>
                `;
                productsContainer.appendChild(productEl);
            });
        }
        function addToCart(id) {
            const product = products.find(item => item.id === id);
            const existingItem = cart.find(item => item.id === id);
            
            if (existingItem) {
                existingItem.quantity += 1;
            } else {
                cart.push({
                    ...product,
                    quantity: 1
                });
            }
            updateCart();
        }
        function removeFromCart(id) {
            cart = cart.filter(item => item.id !== id);
            updateCart();
        }
        function updateQuantity(id, newQuantity) {
            const item = cart.find(item => item.id === id);
            if (item) {
                item.quantity = newQuantity;
                if (item.quantity < 1) {
                    removeFromCart(id);
                } else {
                    updateCart();
                }
            }
        }
        function updateCart() {
            localStorage.setItem('cart', JSON.stringify(cart));
            const totalItems = cart.reduce((total, item) => total + item.quantity, 0);
            cartCount.textContent = totalItems;
            renderCartItems();
        }
        function renderCartItems() {
            cartItemsContainer.innerHTML = '';
            let total = 0;
            if (cart.length === 0) {
                cartItemsContainer.innerHTML = '<p>Your cart is empty</p>';
                cartTotal.textContent = '$0.00';
                return;
            }
            cart.forEach(item => {
                const itemTotal = item.price * item.quantity;
                total += itemTotal;
                const cartItemEl = document.createElement('div');
                cartItemEl.classList.add('cart-item');
                cartItemEl.innerHTML = `
                    <img src="${item.image}" alt="${item.title}" class="cart-item-img">
                    <div class="cart-item-details">
                        <h4 class="cart-item-title">${item.title}</h4>
                        <span class="cart-item-price">$${item.price.toFixed(2)}</span>
                        <div class="cart-item-quantity">
                            <button class="quantity-btn minus" data-id="${item.id}">-</button>
                            <span class="quantity">${item.quantity}</span>
                            <button class="quantity-btn plus" data-id="${item.id}">+</button>
                            <button class="remove-item" data-id="${item.id}">Remove</button>
                        </div>
                    </div>
                `;
                cartItemsContainer.appendChild(cartItemEl);
            });
            
            cartTotal.textContent = `$${total.toFixed(2)}`;
            
            document.querySelectorAll('.minus').forEach(btn => {
                btn.addEventListener('click', (e) => {
                    const id = parseInt(e.target.dataset.id);
                    const item = cart.find(item => item.id === id);
                    if (item) {
                        updateQuantity(id, item.quantity - 1);
                    }
                });
            });
            document.querySelectorAll('.plus').forEach(btn => {
                btn.addEventListener('click', (e) => {
                    const id = parseInt(e.target.dataset.id);
                    const item = cart.find(item => item.id === id);
                    if (item) {
                        updateQuantity(id, item.quantity + 1);
                    }
                });
            });
            document.querySelectorAll('.remove-item').forEach(btn => {
                btn.addEventListener('click', (e) => {
                    const id = parseInt(e.target.dataset.id);
                    removeFromCart(id);
                });
            });
        }
        document.addEventListener('DOMContentLoaded', () => {
            renderProducts();
            renderCartItems();
            document.querySelectorAll('.add-to-cart').forEach(btn => {
                btn.addEventListener('click', (e) => {
                    const id = parseInt(e.target.dataset.id);
                    addToCart(id);
                });
            });
            cartIcon.addEventListener('click', (e) => {
                e.preventDefault();
                cartModal.style.display = 'block';
                document.body.style.overflow = 'hidden';
            });
            closeModal.addEventListener('click', () => {
                cartModal.style.display = 'none';
                document.body.style.overflow = 'auto';
            });
            window.addEventListener('click', (e) => {
                if (e.target === cartModal) {
                    cartModal.style.display = 'none';
                    document.body.style.overflow = 'auto';
                }
            });
        });
    </script>
</body>
</html>
