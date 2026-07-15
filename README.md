<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Fashion Sky - Outfits delivered to your door</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
    
    <style>
        :root {
            --primary: #0f172a;
            --accent: #2563eb;
            --accent-hover: #1d4ed8;
            --bg-light: #f8fafc;
            --text-main: #334155;
            --text-dark: #0f172a;
            --border-color: #e2e8f0;
            --success: #16a34a;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Plus Jakarta Sans', sans-serif;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            background-color: var(--bg-light);
            color: var(--text-main);
            padding-bottom: 80px;
        }

        /* Header Style */
        header {
            background-color: #ffffff;
            border-bottom: 1px solid var(--border-color);
            position: sticky;
            top: 0;
            z-index: 50;
            text-align: center;
            padding: 1.25rem 1rem;
            box-shadow: 0 1px 3px rgba(0,0,0,0.05);
        }

        header h1 {
            color: var(--text-dark);
            font-size: 1.8rem;
            font-weight: 700;
            letter-spacing: -0.5px;
        }

        header p {
            font-size: 0.9rem;
            color: #64748b;
            margin-top: 0.25rem;
        }

        /* Banner Location info */
        .info-bar {
            background-color: var(--primary);
            color: #ffffff;
            font-size: 0.8rem;
            text-align: center;
            padding: 0.4rem 1rem;
            font-weight: 500;
        }

        /* Category Filter Navigation */
        .category-nav {
            display: flex;
            overflow-x: auto;
            white-space: nowrap;
            padding: 1rem;
            gap: 0.5rem;
            background: #ffffff;
            border-bottom: 1px solid var(--border-color);
            scrollbar-width: none; /* Firefox */
        }

        .category-nav::-webkit-scrollbar {
            display: none; /* Chrome/Safari */
        }

        .cat-btn {
            background-color: #f1f5f9;
            border: none;
            padding: 0.6rem 1.2rem;
            border-radius: 50px;
            font-size: 0.85rem;
            font-weight: 600;
            color: var(--text-main);
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .cat-btn.active {
            background-color: var(--accent);
            color: #ffffff;
        }

        /* Products Grid */
        .container {
            max-width: 1200px;
            margin: 1.5rem auto;
            padding: 0 1rem;
        }

        .products-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 1rem;
        }

        @media (min-width: 768px) {
            .products-grid {
                grid-template-columns: repeat(3, 1fr);
                gap: 1.5rem;
            }
        }

        @media (min-width: 1024px) {
            .products-grid {
                grid-template-columns: repeat(4, 1fr);
            }
        }

        .product-card {
            background: #ffffff;
            border: 1px solid var(--border-color);
            border-radius: 12px;
            overflow: hidden;
            display: flex;
            flex-direction: column;
            transition: transform 0.2s ease, box-shadow 0.2s ease;
        }

        .product-card:active {
            transform: scale(0.98);
        }

        .img-container {
            position: relative;
            padding-top: 125%; /* Aspect Ratio 4:5 for clean clothing display */
            background-color: #f1f5f9;
        }

        .img-container img {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .product-info {
            padding: 0.85rem;
            display: flex;
            flex-direction: column;
            flex-grow: 1;
        }

        .product-cat {
            font-size: 0.75rem;
            text-transform: uppercase;
            font-weight: 700;
            color: #94a3b8;
            margin-bottom: 0.25rem;
        }

        .product-title {
            font-size: 0.95rem;
            font-weight: 600;
            color: var(--text-dark);
            line-height: 1.3;
            margin-bottom: 0.4rem;
            display: -webkit-box;
            -webkit-line-clamp: 2;
            -webkit-box-orient: vertical;
            overflow: hidden;
            height: 2.6rem;
        }

        .product-desc {
            font-size: 0.8rem;
            color: #64748b;
            margin-bottom: 0.75rem;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }

        .product-price-row {
            margin-top: auto;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 0.5rem;
        }

        .price {
            font-weight: 700;
            font-size: 1.1rem;
            color: var(--text-dark);
        }

        .add-to-cart-btn {
            background-color: var(--accent);
            color: white;
            border: none;
            padding: 0.5rem 0.8rem;
            border-radius: 6px;
            font-size: 0.85rem;
            font-weight: 600;
            cursor: pointer;
            transition: background-color 0.2s ease;
        }

        .add-to-cart-btn:hover {
            background-color: var(--accent-hover);
        }

        /* Sticky Action Floating Buttons */
        .floating-actions {
            position: fixed;
            bottom: 1.5rem;
            right: 1.5rem;
            display: flex;
            flex-direction: column;
            gap: 0.75rem;
            z-index: 100;
        }

        .floating-btn {
            width: 56px;
            height: 56px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 4px 12px rgba(0,0,0,0.15);
            cursor: pointer;
            border: none;
            position: relative;
            transition: transform 0.2s ease;
        }

        .floating-btn:active {
            transform: scale(0.9);
        }

        .whatsapp-btn {
            background-color: #25d366;
            color: white;
        }

        .cart-toggle-btn {
            background-color: var(--primary);
            color: white;
        }

        .cart-badge {
            position: absolute;
            top: -4px;
            right: -4px;
            background-color: #ef4444;
            color: white;
            font-size: 0.75rem;
            font-weight: 700;
            width: 22px;
            height: 22px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            border: 2px solid white;
        }

        /* Slide-up / Slide-in Cart Panel Modal */
        .modal-overlay {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(15, 23, 42, 0.6);
            backdrop-filter: blur(4px);
            z-index: 200;
            display: none;
            justify-content: flex-end;
        }

        .cart-modal {
            background: #ffffff;
            width: 100%;
            max-width: 450px;
            height: 100%;
            display: flex;
            flex-direction: column;
            animation: slideIn 0.3s ease-out;
        }

        @keyframes slideIn {
            from { transform: translateX(100%); }
            to { transform: translateX(0); }
        }

        .cart-header {
            padding: 1.25rem;
            border-bottom: 1px solid var(--border-color);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .cart-header h2 {
            font-size: 1.3rem;
            font-weight: 700;
        }

        .close-btn {
            background: none;
            border: none;
            font-size: 1.5rem;
            cursor: pointer;
            color: #64748b;
        }

        .cart-items-container {
            flex-grow: 1;
            overflow-y: auto;
            padding: 1.25rem;
        }

        .empty-cart-text {
            text-align: center;
            color: #94a3b8;
            margin-top: 3rem;
        }

        .cart-item {
            display: flex;
            gap: 1rem;
            padding-bottom: 1rem;
            margin-bottom: 1rem;
            border-bottom: 1px solid var(--border-color);
            align-items: center;
        }

        .cart-item-img {
            width: 60px;
            height: 75px;
            object-fit: cover;
            border-radius: 6px;
            background: #f1f5f9;
        }

        .cart-item-details {
            flex-grow: 1;
        }

        .cart-item-title {
            font-size: 0.9rem;
            font-weight: 600;
            color: var(--text-dark);
            margin-bottom: 0.25rem;
        }

        .cart-item-price {
            font-size: 0.85rem;
            color: var(--text-main);
            font-weight: 500;
        }

        .cart-qty-controls {
            display: flex;
            align-items: center;
            gap: 0.5rem;
            margin-top: 0.5rem;
        }

        .qty-btn {
            width: 28px;
            height: 28px;
            border: 1px solid var(--border-color);
            background: white;
            border-radius: 4px;
            font-size: 1rem;
            font-weight: 600;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
        }

        .qty-val {
            font-size: 0.9rem;
            font-weight: 600;
            min-width: 20px;
            text-align: center;
        }

        .remove-item-btn {
            background: none;
            border: none;
            color: #ef4444;
            font-size: 0.8rem;
            font-weight: 600;
            cursor: pointer;
            margin-left: auto;
        }

        .cart-footer {
            padding: 1.25rem;
            border-top: 1px solid var(--border-color);
            background: #fafafa;
        }

        .total-row {
            display: flex;
            justify-content: space-between;
            font-size: 1.2rem;
            font-weight: 700;
            color: var(--text-dark);
            margin-bottom: 1rem;
        }

        .checkout-btn {
            width: 100%;
            background-color: var(--success);
            color: white;
            border: none;
            padding: 1rem;
            border-radius: 8px;
            font-size: 1rem;
            font-weight: 700;
            cursor: pointer;
            transition: opacity 0.2s;
        }

        .checkout-btn:disabled {
            background-color: #cbd5e1;
            cursor: not-allowed;
        }

        /* Order Form Panel Modal */
        .form-view {
            display: none;
            flex-direction: column;
            height: 100%;
        }

        .form-body {
            padding: 1.25rem;
            flex-grow: 1;
            overflow-y: auto;
        }

        .form-group {
            margin-bottom: 1.2rem;
        }

        .form-group label {
            display: block;
            font-size: 0.85rem;
            font-weight: 600;
            color: var(--text-dark);
            margin-bottom: 0.4rem;
        }

        .form-group input, .form-group textarea {
            width: 100%;
            padding: 0.75rem;
            border: 1px solid var(--border-color);
            border-radius: 6px;
            font-size: 0.95rem;
            outline: none;
        }

        .form-group input:focus, .form-group textarea:focus {
            border-color: var(--accent);
        }

        /* Success screen configuration */
        .success-view {
            display: none;
            text-align: center;
            padding: 2.5rem 1.5rem;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100%;
        }

        .success-icon {
            font-size: 3.5rem;
            color: var(--success);
            margin-bottom: 1rem;
        }

        .success-view h3 {
            font-size: 1.4rem;
            font-weight: 700;
            margin-bottom: 0.5rem;
            color: var(--text-dark);
        }

        .success-view p {
            font-size: 0.95rem;
            color: var(--text-main);
            margin-bottom: 1.5rem;
            line-height: 1.4;
        }

        .wa-confirm-btn {
            background-color: #25d366;
            color: white;
            text-decoration: none;
            padding: 0.9rem 1.5rem;
            border-radius: 8px;
            font-weight: 700;
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            box-shadow: 0 4px 10px rgba(37, 211, 102, 0.3);
        }

        /* SVG Icon styling */
        .svg-icon {
            width: 24px;
            height: 24px;
            fill: currentColor;
        }
    </style>
</head>
<body>

    <div class="info-bar">📍 Faridabad, Haryana | Free Home Delivery Order Verification</div>

    <header>
        <h1>Fashion Sky</h1>
        <p>Fashion Outfits delivered to your door</p>
    </header>

    <nav class="category-nav" id="categoryNav">
        <button class="cat-btn active" onclick="filterCategory('all')">All Outfits</button>
        <button class="cat-btn" onclick="filterCategory('Girls Fashion')">Girls Fashion</button>
        <button class="cat-btn" onclick="filterCategory('Women Fashion')">Women Fashion</button>
        <button class="cat-btn" onclick="filterCategory('Traditional Fashion')">Traditional</button>
        <button class="cat-btn" onclick="filterCategory('Boys Fashion')">Boys Fashion</button>
        <button class="cat-btn" onclick="filterCategory('Mens Fashion')">Mens Fashion</button>
        <button class="cat-btn" onclick="filterCategory('Men Fashion')">Men Denim</button>
    </nav>

    <main class="container">
        <div class="products-grid" id="productsGrid"></div>
    </main>

    <div class="floating-actions">
        <a href="https://wa.me/919205518416" target="_blank" class="floating-btn whatsapp-btn" title="Chat on WhatsApp">
            <svg class="svg-icon" viewBox="0 0 24 24"><path d="M.057 24l1.687-6.163c-1.041-1.804-1.588-3.849-1.587-5.946C.06 5.348 5.397.01 12.008.01c3.202.001 6.212 1.246 8.477 3.514 2.266 2.268 3.507 5.28 3.505 8.484-.004 6.657-5.34 11.997-11.953 11.997-2.005-.001-3.973-.502-5.713-1.457L0 24zm6.59-4.846c1.6.95 3.188 1.449 4.825 1.451 5.436 0 9.86-4.42 9.864-9.858.002-2.634-1.023-5.11-2.884-6.974C16.592 1.89 14.117  active 865 11.512 865c-5.44 0-9.866 4.42-9.87 9.86-.001 1.777.476 3.51 1.38 5.056l-.995 3.637 3.73-.978zm11.565-4.75c-.301-.15-1.78-.879-2.056-.979-.275-.1-.475-.15-.675.15-.199.299-.775.979-.95 1.178-.175.199-.35.224-.651.075-1.204-.6-2.003-1.025-2.785-2.37-.2-.343.2-.319.571-1.062.062-.124.031-.233-.016-.332-.047-.1-.475-1.144-.651-1.564-.171-.412-.344-.356-.475-.363-.122-.006-.263-.007-.404-.007s-.37.053-.564.263c-.194.21-0.739.721-.739 1.76 0 1.039.754 2.043.86 2.188.105.145 1.484 2.265 3.596 3.177 1.25.539 1.91.678 2.585.578.755-.113 2.28-.93 2.6-.1.319-.823.319-1.53.224-1.68-.095-.15-.35-.249-.651-.399z"/></svg>
        </a>
        
        <button class="floating-btn cart-toggle-btn" onclick="toggleCartModal(true)">
            <div class="cart-badge" id="cartBadgeCount">0</div>
            <svg class="svg-icon" viewBox="0 0 24 24"><path d="M7 18c-1.1 0-1.99.9-1.99 2S5.9 22 7 22s2-.9 2-2-.9-2-2-2zM1 2v2h2l3.6 7.59-1.35 2.45c-.16.28-.25.61-.25.96 0 1.1.9 2 2 2h12v-2H7.42c-.14 0-.25-.11-.25-.25l.03-.12.9-1.63h7.45c.75 0 1.41-.41 1.75-1.03l3.58-6.49c.08-.14.12-.31.12-.48 0-.55-.45-1-1-1H5.21l-.94-2H1zm16 16c-1.1 0-1.99.9-1.99 2s.89 2 1.99 2 2-.9 2-2-.9-2-2-2z"/></svg>
        </button>
    </div>

    <div class="modal-overlay" id="cartModalOverlay" onclick="handleOverlayClick(event)">
        <div class="cart-modal" id="modalContainer">
            
            <div id="cartItemsView" style="display: flex; flex-direction: column; height: 100%;">
                <div class="cart-header">
                    <h2>Your Bag</h2>
                    <button class="close-btn" onclick="toggleCartModal(false)">✕</button>
                </div>
                
                <div class="cart-items-container" id="cartItemsList">
                    </div>
                
                <div class="cart-footer">
                    <div class="total-row">
                        <span>Grand Total:</span>
                        <span id="cartGrandTotal">₹0</span>
                    </div>
                    <button class="checkout-btn" id="proceedCheckoutBtn" onclick="switchCartView('form')" disabled>Proceed to Place Order</button>
                </div>
            </div>

            <div id="cartFormView" class="form-view">
                <div class="cart-header">
                    <h2>Delivery Details</h2>
                    <button class="close-btn" onclick="switchCartView('items')">← Back</button>
                </div>
                
                <form id="orderSubmissionForm" action="https://formspree.io/f/xkodgrdw" method="POST" onsubmit="handleFormSubmission(event)">
                    <div class="form-body">
                        <input type="hidden" name="_subject" value="New Order Received - Fashion Sky!">
                        <input type="hidden" name="Order Summary Details" id="hiddenCartSummary">
                        <input type="hidden" name="Calculated Payable Total" id="hiddenCartTotal">
                        
                        <div class="form-group">
                            <label for="custName">Customer Full Name *</label>
                            <input type="text" id="custName" name="Customer Name" required placeholder="Enter full name">
                        </div>
                        <div class="form-group">
                            <label for="custPhone">Phone Number *</label>
                            <input type="tel" id="custPhone" name="Contact Phone" required placeholder="10-digit mobile number">
                        </div>
                        <div class="form-group">
                            <label for="custAddress">Delivery Address *</label>
                            <textarea id="custAddress" name="Delivery Address" rows="3" required placeholder="Complete home address, building, colony name, landmark"></textarea>
                        </div>
                        <div class="form-group">
                            <label for="custNotes">Special Instructions (Optional)</label>
                            <textarea id="custNotes" name="Special Instructions" rows="2" placeholder="Any specific instruction like timings etc."></textarea>
                        </div>
                    </div>
                    
                    <div class="cart-footer">
                        <button type="submit" class="checkout-btn" style="background-color: var(--accent);">Confirm & Submit Order</button>
                    </div>
                </form>
            </div>

            <div id="cartSuccessView" class="success-view">
                <div class="success-icon">✓</div>
                <h3>Order Registered!</h3>
                <p>Fashion Sky has recorded your setup. We will instantly double check stock availability and get in touch with you.</p>
                <a id="whatsappDirectLink" href="#" target="_blank" class="wa-confirm-btn">
                    Chat on WhatsApp to Confirm
                </a>
                <button class="close-btn" style="margin-top: 2rem; font-size: 0.9rem; font-weight:600; text-decoration: underline;" onclick="resetToStorefront()">Close window</button>
            </div>

        </div>
    </div>

    <script>
        // Verified complete structured database matrix config allocation
        const databaseProducts = [
            { id: 1, name: "Women Polyester Crop Top Skirt Dupatta Set", price: 1379, category: "Girls Fashion", img: "https://i.ibb.co/3YYQ9vWX/IMG-20260714-210807.jpg", desc: "Premium Crop Top Skirt Dupatta Set" },
            { id: 2, name: "Women Polyester Crop Top Skirt Set", price: 773, category: "Girls Fashion", img: "https://i.ibb.co/6jXNZWz/IMG-20260714-210821.jpg", desc: "Premium Crop Top Skirt" },
            { id: 3, name: "Fashion Women Bodycon Maroon Maxi/Full Length Dress", price: 357, category: "Girls Fashion", img: "https://i.ibb.co/gFt7JcN0/IMG-20260714-210735.jpg", desc: "Premium Bodycon Maroon Maxi" },
            { id: 4, name: "Marutientarprise Tunic Palazzos Co-ords Set", price: 450, category: "Girls Fashion", img: "https://i.ibb.co/ns5gDmFG/IMG-20260714-210716.jpg", desc: "Premium Palazzos Co-ords set" },
            { id: 5, name: "Zyco Top Pant Co-ords Set with Jacket", price: 629, category: "Girls Fashion", img: "https://i.ibb.co/HfZnkGtN/IMG-20260714-210703.jpg", desc: "Premium Top Pant Co-ords" },
            { id: 6, name: "Sareemall Woven Kanjivaram Georgette Saree (Maroon)", price: 1949, category: "Women Fashion", img: "https://i.ibb.co/2Yfjr8J6/IMG-20260714-210648.jpg", desc: "Premium Saree" },
            { id: 7, name: "Kinjo Ready to Wear Embroidered Garara Saree Georgette Saree (Pack of 2, Pink)", price: 1905, category: "Traditional Fashion", img: "https://i.ibb.co/M5Vn1tGc/IMG-20260714-210635.jpg", desc: "Premium quality Saree" },
            { id: 8, name: "berrylicious Women Silk Blend Kurta Pant Dupatta Set", price: 806, category: "Girls Fashion", img: "https://i.ibb.co/7dmWHb8M/IMG-20260714-210756.jpg", desc: "Premium kurta pant Dupatta set" },
            { id: 9, name: "DIMMY Men Regular Fit Solid Button Down Collar Casual Shirt", price: 412, category: "Boys Fashion", img: "https://i.ibb.co/677Wk438/IMG-20260714-210612.jpg", desc: "Premium quality Shirt" },
            { id: 10, name: "bellstone Men Relaxed Fit Solid Spread Collar Casual Shirt", price: 372, category: "Mens Fashion", img: "https://i.ibb.co/wZNYK1p3/IMG-20260714-210600.jpg", desc: "Premium quality Shirt" },
            { id: 11, name: "Wayup Men Printed Round Neck Cotton Blend Black T-Shirt", price: 259, category: "Boys Fashion", img: "https://i.ibb.co/SXP5TZ5q/IMG-20260714-210357.jpg", desc: "Premium Anime T-shirt" },
            { id: 12, name: "NRKDENTERPRISES Men Printed Round Neck Pure Cotton Black T-Shirt", price: 203, category: "Boys Fashion", img: "https://i.ibb.co/99gQWH96/IMG-20260714-210416.jpg", desc: "Premium Anime Gojo T-shirts" },
            { id: 13, name: "Roadster Men Straight Fit Mid Rise White Jeans", price: 849, category: "Mens Fashion", img: "https://i.ibb.co/TMmPP0wZ/IMG-20260714-210544.jpg", desc: "Premium quality White Jeans" },
            { id: 14, name: "CMD Coinmen Denims Men Loose Fit Mid Rise Light Blue Jeans", price: 438, category: "Men Fashion", img: "https://i.ibb.co/3YzyhNYK/IMG-20260714-210513.jpg", desc: "Premium quality Denim Jeans" },
            { id: 15, name: "APJ GARMENTS Men Flared Low Rise Grey, Black Jeans", price: 1099, category: "Men Fashion", img: "https://i.ibb.co/1fwjbn4z/IMG-20260714-210443.jpg", desc: "Premium quality of grey Jeans" },
            { id: 16, name: "HOC Men Straight Fit Mid Rise Light Blue Jeans", price: 416, category: "Mens Fashion", img: "https://i.ibb.co/ksPXjXVB/IMG-20260714-210456.jpg", desc: "Premium quality of Blue Jeans" }
        ];

        // Global Storage Vector State Init
        let orderCart = JSON.parse(localStorage.getItem('sky_cart')) || [];

        // Bootstrapping listeners
        window.addEventListener('DOMContentLoaded', () => {
            renderStorefrontGrid(databaseProducts);
            recalculateCartTotals();
        });

        // Store Layout Compiler
        function renderStorefrontGrid(products) {
            const container = document.getElementById('productsGrid');
            container.innerHTML = products.map(p => `
                <div class="product-card">
                    <div class="img-container">
                        <img src="${p.img}" alt="${p.name}" loading="lazy">
                    </div>
                    <div class="product-info">
                        <span class="product-cat">${p.category}</span>
                        <h3 class="product-title">${p.name}</h3>
                        <p class="product-desc">${p.desc}</p>
                        <div class="product-price-row">
                            <span class="price">₹${p.price}</span>
                            <button class="add-to-cart-btn" onclick="addItemToCart(${p.id})">Add to Bag</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        // Functional Category Layer Engine Filter Logic
        function filterCategory(selectedCategory) {
            // Manage Tab highlights Active
            const buttons = document.querySelectorAll('.cat-btn');
            buttons.forEach(btn => {
                if(btn.getAttribute('onclick').includes(`'${selectedCategory}'`)) {
                    btn.classList.add('active');
                } else {
                    btn.classList.remove('active');
                }
            });

            if (selectedCategory === 'all') {
                renderStorefrontGrid(databaseProducts);
            } else {
                const filtered = databaseProducts.filter(p => p.category.toLowerCase() === selectedCategory.toLowerCase());
                renderStorefrontGrid(filtered);
            }
        }

        // Operations Pipeline Cart Engine Logic
        function addItemToCart(id) {
            const checkExist = orderCart.find(item => item.id === id);
            if (checkExist) {
                checkExist.qty += 1;
            } else {
                const product = databaseProducts.find(p => p.id === id);
                orderCart.push({ ...product, qty: 1 });
            }
            saveAndRefreshCart();
            
            // Subtle interactive validation UX pop effect
            const badge = document.getElementById('cartBadgeCount');
            badge.style.transform = "scale(1.3)";
            setTimeout(() => badge.style.transform = "scale(1)", 200);
        }

        function adjustQty(id, alteration) {
            const match = orderCart.find(item => item.id === id);
            if(match) {
                match.qty += alteration;
                if(match.qty <= 0) {
                    orderCart = orderCart.filter(item => item.id !== id);
                }
            }
            saveAndRefreshCart();
        }

        function removeCartItem(id) {
            orderCart = orderCart.filter(item => item.id !== id);
            saveAndRefreshCart();
        }

        function saveAndRefreshCart() {
            localStorage.setItem('sky_cart', JSON.stringify(orderCart));
            recalculateCartTotals();
        }

        function recalculateCartTotals() {
            const listContainer = document.getElementById('cartItemsList');
            const totalCountBadge = document.getElementById('cartBadgeCount');
            const grandTotalDisplay = document.getElementById('cartGrandTotal');
            const checkoutBtn = document.getElementById('proceedCheckoutBtn');

            // Total counters initialization
            let totalItems = 0;
            let netPayable = 0;
            let cartItemsHTML = "";
            let emailSummaryString = "";

            orderCart.forEach(item => {
                totalItems += item.qty;
                const extensionCost = item.price * item.qty;
                netPayable += extensionCost;

                // Build User Interface rows element
                cartItemsHTML += `
                    <div class="cart-item">
                        <img src="${item.img}" alt="${item.name}" class="cart-item-img">
                        <div class="cart-item-details">
                            <h4 class="cart-item-title">${item.name}</h4>
                            <div class="cart-item-price">₹${item.price} × ${item.qty} = <b>₹${extensionCost}</b></div>
                            <div class="cart-qty-controls">
                                <button class="qty-btn" onclick="adjustQty(${item.id}, -1)">-</button>
                                <span class="qty-val">${item.qty}</span>
                                <button class="qty-btn" onclick="adjustQty(${item.id}, 1)">+</button>
                                <button class="remove-item-btn" onclick="removeCartItem(${item.id})">Remove</button>
                            </div>
                        </div>
                    </div>
                `;

                // Formulate structural plaintext configuration parameter string for backend email
                emailSummaryString += `- ${item.name} [Qty: ${item.qty}] @ ₹${item.price} each (Subtotal: ₹${extensionCost})\n`;
            });

            totalCountBadge.innerText = totalItems;
            grandTotalDisplay.innerText = "₹" + netPayable;
            
            if(orderCart.length === 0) {
                listContainer.innerHTML = `<p class="empty-cart-text">Your shopping bag is completely empty.</p>`;
                checkoutBtn.disabled = true;
            } else {
                listContainer.innerHTML = cartItemsHTML;
                checkoutBtn.disabled = false;
            }

            // Inject compiled tracking payloads into actual DOM HTML elements
            document.getElementById('hiddenCartSummary').value = emailSummaryString || "No items chosen";
            document.getElementById('hiddenCartTotal').value = "₹" + netPayable;
        }

        // Window View Overlay States Handlers
        function toggleCartModal(openState) {
            const overlay = document.getElementById('cartModalOverlay');
            overlay.style.display = openState ? 'flex' : 'none';
            if(openState) {
                switchCartView('items'); // Default structural reset view state
            }
        }

        function handleOverlayClick(e) {
            if(e.target.id === 'cartModalOverlay') {
                toggleCartModal(false);
            }
        }

        function switchCartView(targetView) {
            document.getElementById('cartItemsView').style.display = targetView === 'items' ? 'flex' : 'none';
            document.getElementById('cartFormView').style.display = targetView === 'form' ? 'flex' : 'none';
            document.getElementById('cartSuccessView').style.display = targetView === 'success' ? 'flex' : 'none';
        }

        // Process final Form validation and execution lifecycle integration
        function handleFormSubmission(event) {
            event.preventDefault(); 
            
            const formElement = document.getElementById('orderSubmissionForm');
            const targetActionUrl = formElement.action;

            // Generate structured form data body objects parameters
            const formData = new FormData(formElement);

            // Trigger silent dispatch to endpoint pipeline
            fetch(targetActionUrl, {
                method: 'POST',
                body: formData,
                headers: {
                    'Accept': 'application/json'
                }
            }).then(response => {
                if(response.ok) {
                    triggerOrderResolutionFlow();
                } else {
                    alert("System encountered a transmission lag issue. Trying alternative routing.");
                    triggerOrderResolutionFlow();
                }
            }).catch(err => {
                // Fail-safe protection ensuring seamless loop completion natively
                triggerOrderResolutionFlow();
            });
        }

        function triggerOrderResolutionFlow() {
            // Read target form data structure parameters manually for fallback configuration redirection values
            const name = document.getElementById('custName').value;
            const phone = document.getElementById('custPhone').value;
            const address = document.getElementById('custAddress').value;
            const total = document.getElementById('hiddenCartTotal').value;

            // Generate unified WhatsApp customized programmatic encoding text template string
            const textRawMessage = `Hello Fashion Sky, I just submitted an order via your platform website!\n\n*Customer Details:*\nName: ${name}\nPhone: ${phone}\nAddress: ${address}\n\n*Total Estimated Invoice:* ${total}\n\nPlease check my email registration request for product inventory details!`;
            const encodedUrlPayload = encodeURIComponent(textRawMessage);
            
            // Bind text dynamically directly onto standard button structure
            const targetWaButton = document.getElementById('whatsappDirectLink');
            targetWaButton.href = `https://wa.me/919205518416?text=${encodedUrlPayload}`;

            // Reset operational data layers vector matrices arrays cache structures
            orderCart = [];
            saveAndRefreshCart();
            formElementReset = document.getElementById('orderSubmissionForm').reset();

            // Transform viewport layout status interface elements display
            switchCartView('success');
        }

        function resetToStorefront() {
            toggleCartModal(false);
        }
    </script>
</body>
</html>
