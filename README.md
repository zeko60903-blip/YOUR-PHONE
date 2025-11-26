# YOUR-PHONE
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Phone - متجر الهواتف</title>
    <link rel="stylesheet" href="styles.css">
    <link rel="icon" href="https://via.placeholder.com/32x32?text=MP" type="image/x-icon">
</head>
<body>
    <header>
        <div class="logo">
            <h1>My Phone</h1>
        </div>
        <nav>
            <ul>
                <li><a href="#home">الرئيسية</a></li>
                <li><a href="#products">المنتجات</a></li>
                <li><a href="#cart">السلة</a></li>
                <li><a href="#contact">اتصل بنا</a></li>
            </ul>
        </nav>
        <div class="search">
            <input type="text" placeholder="ابحث عن هاتف...">
            <button>بحث</button>
        </div>
    </header>

    <section id="home" class="hero">
        <h2>اكتشف أحدث الهواتف في السعودية</h2>
        <p>عروض خاصة على iPhone، Samsung، وغيرها!</p>
        <button>تسوق الآن</button>
    </section>

    <section id="products">
        <h2>الهواتف المتاحة</h2>
        <div class="categories">
            <button class="category-btn active" data-category="all">الكل</button>
            <button class="category-btn" data-category="iphone">iPhone</button>
            <button class="category-btn" data-category="samsung">Samsung</button>
            <button class="category-btn" data-category="accessories">إكسسوارات</button>
        </div>
        <div class="product-grid">
            <div class="product" data-category="iphone">
                <img src="https://via.placeholder.com/200x200?text=iPhone+15" alt="iPhone 15">
                <h3>iPhone 15</h3>
                <p>سعر: 3999 ريال</p>
                <button class="add-to-cart" data-name="iPhone 15" data-price="3999">أضف إلى السلة</button>
            </div>
            <div class="product" data-category="samsung">
                <img src="https://via.placeholder.com/200x200?text=Samsung+S24" alt="Samsung Galaxy S24">
                <h3>Samsung Galaxy S24</h3>
                <p>سعر: 2999 ريال</p>
                <button class="add-to-cart" data-name="Samsung Galaxy S24" data-price="2999">أضف إلى السلة</button>
            </div>
            <div class="product" data-category="accessories">
                <img src="https://via.placeholder.com/200x200?text=Case" alt="غطاء هاتف">
                <h3>غطاء هاتف</h3>
                <p>سعر: 99 ريال</p>
                <button class="add-to-cart" data-name="غطاء هاتف" data-price="99">أضف إلى السلة</button>
            </div>
            <!-- Add more products as needed -->
        </div>
    </section>

    <section id="cart">
        <h2>سلة التسوق</h2>
        <ul id="cart-items"></ul>
        <p>المجموع: <span id="total">0</span> ريال</p>
        <button id="checkout">الدفع</button>
    </section>

    <footer>
        <p>&copy; 2023 My Phone. جميع الحقوق محفوظة.</p>
        <div class="social">
            <a href="#">فيسبوك</a> | <a href="#">تويتر</a>
        </div>
    </footer>

    <script src="script.js"></script>
</body>
</html>
body {
    font-family: 'Arial', sans-serif;
    margin: 0;
    padding: 0;
    background-color: #f9f9f9;
    direction: rtl;
    text-align: right;
}

header {
    background-color: #28a745;
    color: white;
    padding: 1rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
}

.logo h1 {
    margin: 0;
}

nav ul {
    list-style: none;
    padding: 0;
    display: flex;
}

nav ul li {
    margin: 0 1rem;
}

nav a {
    color: white;
    text-decoration: none;
}

.search {
    display: flex;
}

.search input {
    padding: 0.5rem;
    border: none;
    border-radius: 4px 0 0 4px;
}

.search button {
    padding: 0.5rem;
    background-color: #218838;
    color: white;
    border: none;
    border-radius: 0 4px 4px 0;
    cursor: pointer;
}

.hero {
    background: url('https://via.placeholder.com/1200x400?text=Phones+Banner') no-repeat center/cover;
    color: white;
    text-align: center;
    padding: 4rem 2rem;
}

.hero button {
    background-color: #ffc107;
    color: black;
    border: none;
    padding: 1rem 2rem;
    font-size: 1.2rem;
    cursor: pointer;
    margin-top: 1rem;
}

#products {
    padding: 2rem;
    text-align: center;
}

.categories {
    margin-bottom: 2rem;
}

.category-btn {
    background-color: #ddd;
    border: none;
    padding: 0.5rem 1rem;
    margin: 0 0.5rem;
    cursor: pointer;
}

.category-btn.active {
    background-color: #28a745;
    color: white;
}

.product-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 1rem;
}

.product {
    background: white;
    border: 1px solid #ddd;
    padding: 1rem;
    text-align: center;
    border-radius: 8px;
}

.product img {
    max-width: 100%;
    height: auto;
}

button {
    background-color: #28a745;
    color: white;
    border: none;
    padding: 0.5rem 1rem;
    cursor: pointer;
    margin-top: 0.5rem;
}

button:hover {
    background-color: #218838;
}

#cart {
    padding: 2rem;
    background-color: #fff;
    margin: 2rem 0;
}

footer {
    background-color: #333;
    color: white;
    text-align: center;
    padding: 1rem;
}

.social a {
    color: #28a745;
    text-decoration: none;
    margin: 0 0.5rem;
}

@media (max-width: 768px) {
    header {
        flex-direction: column;
        text-align: center;
    }
    .product-grid {
        grid-template-columns: 1fr;
    }
}
document.addEventListener('DOMContentLoaded', () => {
    const cartItems = document.getElementById('cart-items');
    const totalSpan = document.getElementById('total');
    const checkoutBtn = document.getElementById('checkout');
    let cart = JSON.parse(localStorage.getItem('cart')) || [];
    let total = 0;

    // Update cart display
    function updateCart() {
        cartItems.innerHTML = '';
        total = 0;
        cart.forEach(item => {
            const li = document.createElement('li');
            li.textContent = `${item.name} - ${item.price} ريال`;
            cartItems.appendChild(li);
            total += parseFloat(item.price);
        });
        totalSpan.textContent = total.toFixed(2);
        localStorage.setItem('cart', JSON.stringify(cart));
    }

    // Add to cart
    document.querySelectorAll('.add-to-cart').forEach(button => {
        button.addEventListener('click', () => {
            const name = button.getAttribute('data-name');
            const price = button.getAttribute('data-price');
            cart.push({ name, price });
            updateCart();
            alert('تم إضافة المنتج إلى السلة!');
        });
    });

    // Category filtering
    document.querySelectorAll('.category-btn').forEach(btn => {
        btn.addEventListener('click', () => {
            document.querySelectorAll('.category-btn').forEach(b => b.classList.remove('active'));
            btn.classList.add('active');
            const category = btn.getAttribute('data-category');
            document.querySelectorAll('.product').forEach(product => {
                if (category === 'all' || product.getAttribute('data-category') === category) {
                    product.style.display = 'block';
                } else {
                    product.style.display = 'none';
                }
            });
        });
    });

    // Checkout
    checkoutBtn.addEventListener('click', () => {
        if (cart.length > 0) {
            alert('تم الدفع بنجاح! (هذا عرض تجريبي)');
            cart = [];
            updateCart();
        } else {
            alert('السلة فارغة.');
        }
    });

    updateCart(); // Load on page load
});
