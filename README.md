<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vastramanjiri | Luxury Sarees</title>
    <style>
        :root {
            --gold: #d4af37;
            --maroon: #800000;
        }

        body {
            margin: 0;
            font-family: 'Playfair Display', serif;
            background-color: #fffaf0;
            color: var(--maroon);
        }

        header {
            background-color: var(--maroon);
            color: var(--gold);
            padding: 20px;
            text-align: center;
            box-shadow: 0 4px 10px rgba(0,0,0,0.2);
        }

        .container { padding: 20px; max-width: 1200px; margin: auto; }

        /* Saree Grid */
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
        }

        .product-card {
            background: white;
            border: 1px solid var(--gold);
            padding: 15px;
            text-align: center;
            border-radius: 8px;
            transition: 0.3s;
        }

        .product-card:hover { transform: translateY(-5px); box-shadow: 0 5px 15px rgba(0,0,0,0.1); }

        .product-card img {
            width: 100%;
            height: 300px;
            object-fit: cover;
            border-radius: 5px;
        }

        .price { font-size: 1.5rem; font-weight: bold; margin: 10px 0; }

        .btn {
            background-color: var(--maroon);
            color: white;
            border: none;
            padding: 10px 20px;
            cursor: pointer;
            width: 100%;
            border-radius: 4px;
            font-size: 1rem;
        }

        /* Cart & Payment Modal */
        #payment-modal {
            display: none;
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.7);
            justify-content: center;
            align-items: center;
            z-index: 1000;
        }

        .modal-content {
            background: white;
            padding: 30px;
            border-radius: 10px;
            width: 90%;
            max-width: 400px;
        }

        input {
            width: 100%;
            padding: 10px;
            margin: 10px 0;
            border: 1px solid #ccc;
            border-radius: 4px;
            box-sizing: border-box;
        }

        .card-expiry-cvv { display: flex; gap: 10px; }
    </style>
</head>
<body>

<header>
    <h1>VASTRAMANJIRI</h1>
    <p>Weave of Traditions</p>
</header>

<div class="container">
    <div class="grid">
        <div class="product-card">
            <img src="https://images.unsplash.com/photo-1610030469983-98e550d6193c?auto=format&fit=crop&w=400" alt="Silk Saree">
            <h3>Kanchipuram Silk</h3>
            <p class="price">₹4,999</p>
            <button class="btn" onclick="openPayment()">Add to Cart & Pay</button>
        </div>

        <div class="product-card">
            <img src="https://images.unsplash.com/photo-1583391733956-3750e0ff4e8b?auto=format&fit=crop&w=400" alt="Banarasi Saree">
            <h3>Pure Banarasi</h3>
            <p class="price">₹7,499</p>
            <button class="btn" onclick="openPayment()">Add to Cart & Pay</button>
        </div>
    </div>
</div>

<div id="payment-modal">
    <div class="modal-content">
        <h2 style="color: var(--maroon);">Payment Details</h2>
        <p>Debit / Credit Card</p>
        <input type="text" placeholder="Cardholder Name">
        <input type="text" placeholder="Card Number (16 Digits)" maxlength="16">
        <div class="card-expiry-cvv">
            <input type="text" placeholder="MM/YY" maxlength="5">
            <input type="password" placeholder="CVV" maxlength="3">
        </div>
        <button class="btn" style="background-color: #27ae60;" onclick="processPayment()">Confirm Purchase</button>
        <button class="btn" style="background-color: #7f8c8d; margin-top: 5px;" onclick="closePayment()">Cancel</button>
    </div>
</div>

<script>
    function openPayment() {
        document.getElementById('payment-modal').style.display = 'flex';
    }

    function closePayment() {
        document.getElementById('payment-modal').style.display = 'none';
    }

    function processPayment() {
        alert("Processing Payment for Vastramanjiri...");
        alert("Thank you for your order! This is a demo. For real payments, integrate a payment gateway.");
        closePayment();
    }
</script>

</body>
</html>
