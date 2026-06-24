<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BuyGadget by Sabrina · Toko Gadget</title>
    <!-- Font Awesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Roboto, system-ui, -apple-system, sans-serif;
        }

        body {
            background: #f5f7fa;
        }

        /* ===== HEADER ===== */
        .top-header {
            background: #0b1a33;
            color: #94a3b8;
            padding: 0.4rem 2rem;
            font-size: 0.75rem;
            display: flex;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 0.5rem;
        }
        .top-header a {
            color: #94a3b8;
            text-decoration: none;
            margin: 0 0.6rem;
            cursor: pointer;
            transition: 0.2s;
        }
        .top-header a:hover {
            color: white;
        }
        .top-header .right a {
            margin: 0 0.3rem;
        }
        .top-header .right a.active-link {
            color: #60a5fa;
        }

        .main-header {
            background: white;
            padding: 0.8rem 2rem;
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            border-bottom: 2px solid #eef2f6;
            gap: 1rem;
        }
        .main-header .brand {
            display: flex;
            align-items: center;
            gap: 0.6rem;
        }
        .main-header .brand h1 {
            font-size: 1.8rem;
            font-weight: 800;
            color: #0b1a33;
        }
        .main-header .brand h1 i {
            color: #2563eb;
            margin-right: 4px;
        }
        .main-header .brand span {
            background: #2563eb;
            color: white;
            font-size: 0.65rem;
            font-weight: 700;
            padding: 0.15rem 0.7rem;
            border-radius: 40px;
        }
        .main-header .search-box {
            flex: 1;
            max-width: 500px;
            min-width: 150px;
            background: #f1f5f9;
            border-radius: 60px;
            padding: 0.4rem 1.2rem;
            display: flex;
            align-items: center;
            gap: 8px;
            border: 1px solid #e2e8f0;
        }
        .main-header .search-box input {
            border: none;
            background: transparent;
            padding: 0.4rem 0;
            width: 100%;
            outline: none;
            font-size: 0.9rem;
        }
        .main-header .search-box i {
            color: #94a3b8;
        }
        .main-header .cart-icon {
            font-size: 1.4rem;
            color: #0b1a33;
            position: relative;
            cursor: pointer;
            transition: 0.2s;
            display: flex;
            align-items: center;
            gap: 0.4rem;
        }
        .main-header .cart-icon:hover {
            color: #2563eb;
        }
        .main-header .cart-icon .badge {
            position: absolute;
            top: -8px;
            right: -10px;
            background: #2563eb;
            color: white;
            border-radius: 40px;
            font-size: 0.65rem;
            font-weight: 700;
            padding: 0.1rem 0.5rem;
        }

        /* ===== CONTAINER ===== */
        .container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 1.5rem 1.5rem 2rem;
            background: white;
        }

        /* ===== SIDEBAR + CONTENT ===== */
        .main-grid {
            display: grid;
            grid-template-columns: 220px 1fr;
            gap: 2rem;
            margin-top: 0.5rem;
        }

        .sidebar {
            background: #f8fafc;
            border-radius: 16px;
            padding: 1.2rem;
            border: 1px solid #e9edf2;
            height: fit-content;
        }
        .sidebar h3 {
            font-size: 0.8rem;
            text-transform: uppercase;
            letter-spacing: 1px;
            color: #475569;
            margin-bottom: 0.8rem;
            border-bottom: 2px solid #e2e8f0;
            padding-bottom: 0.5rem;
            display: flex;
            align-items: center;
            gap: 6px;
        }
        .sidebar ul {
            list-style: none;
        }
        .sidebar li {
            padding: 0.4rem 0 0.4rem 0.2rem;
            font-weight: 600;
            color: #1e293b;
            border-bottom: 1px solid #edf2f7;
            font-size: 0.9rem;
            display: flex;
            align-items: center;
            gap: 8px;
            cursor: default;
        }
        .sidebar li i {
            width: 18px;
            color: #2563eb;
            font-size: 0.8rem;
        }
        .sidebar li:last-child {
            border-bottom: none;
        }

        /* ===== SERVICE ROW ===== */
        .service-row {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 1rem;
            margin: 0 0 1.8rem;
            background: #f8fafc;
            padding: 1.2rem;
            border-radius: 20px;
            border: 1px solid #e9edf2;
        }
        .service-item {
            display: flex;
            align-items: center;
            gap: 10px;
            cursor: pointer;
            transition: 0.2s;
            padding: 0.2rem 0.4rem;
            border-radius: 12px;
        }
        .service-item:hover {
            background: #e9edf2;
        }
        .service-item i {
            font-size: 1.6rem;
            color: #2563eb;
            width: 36px;
        }
        .service-item div {
            font-size: 0.75rem;
            line-height: 1.3;
            font-weight: 500;
            color: #1e293b;
        }
        .service-item div strong {
            display: block;
            font-weight: 700;
            color: #0b1a33;
        }

        /* ===== PRODUCT GRID ===== */
        .product-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
            gap: 1.2rem;
            margin-bottom: 2rem;
        }

        .product-card {
            background: white;
            border-radius: 20px;
            padding: 0.8rem 0.6rem 0.8rem;
            box-shadow: 0 2px 8px rgba(0,0,0,0.03);
            border: 1px solid #eef2f6;
            transition: 0.2s;
            display: flex;
            flex-direction: column;
            align-items: center;
            text-align: center;
            position: relative;
        }
        .product-card:hover {
            transform: translateY(-4px);
            box-shadow: 0 12px 24px rgba(0,0,0,0.05);
            border-color: #cbd5e1;
        }
        .product-card .brand-tag {
            position: absolute;
            top: 8px;
            left: 8px;
            background: #2563eb10;
            color: #2563eb;
            font-weight: 700;
            font-size: 0.55rem;
            padding: 0.15rem 0.6rem;
            border-radius: 40px;
            border: 1px solid #2563eb20;
        }
        .product-card .product-icon {
            font-size: 2.8rem;
            color: #1e293b;
            background: #f1f5f9;
            width: 70px;
            height: 70px;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 60px;
            margin-bottom: 0.4rem;
        }
        .product-card h4 {
            font-size: 0.9rem;
            font-weight: 700;
            color: #0b1a33;
            margin-top: 0.1rem;
        }
        .product-card .spec {
            font-size: 0.65rem;
            color: #64748b;
            margin: 0.1rem 0 0.2rem;
            line-height: 1.3;
            width: 100%;
            display: -webkit-box;
            -webkit-line-clamp: 2;
            -webkit-box-orient: vertical;
            overflow: hidden;
        }
        .product-card .price {
            font-weight: 800;
            font-size: 1.1rem;
            color: #0b1a33;
            margin: 0.2rem 0 0.1rem;
        }
        .product-card .btn-actions {
            display: flex;
            gap: 0.3rem;
            width: 100%;
            margin-top: 0.3rem;
        }
        .product-card .btn-buy {
            background: #2563eb;
            border: none;
            color: white;
            font-weight: 700;
            padding: 0.3rem 0.6rem;
            border-radius: 60px;
            font-size: 0.65rem;
            cursor: pointer;
            transition: 0.1s;
            box-shadow: 0 3px 8px #2563eb30;
            flex: 1;
        }
        .product-card .btn-buy:active {
            transform: scale(0.94);
        }
        .product-card .btn-wishlist {
            background: #f1f5f9;
            border: 1px solid #e2e8f0;
            color: #64748b;
            font-weight: 700;
            padding: 0.3rem 0.6rem;
            border-radius: 60px;
            font-size: 0.65rem;
            cursor: pointer;
            transition: 0.1s;
            min-width: 36px;
        }
        .product-card .btn-wishlist:hover {
            background: #e2e8f0;
        }
        .product-card .btn-wishlist.active {
            background: #fee2e2;
            color: #ef4444;
            border-color: #fecaca;
        }

        /* ===== TOP CATEGORIES ===== */
        .top-categories {
            margin: 0.2rem 0 1.2rem;
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            gap: 0.6rem 1.2rem;
            border-top: 2px solid #f0f2f5;
            padding-top: 1.2rem;
        }
        .top-categories .label {
            font-weight: 700;
            color: #334155;
            font-size: 0.85rem;
        }
        .category-chip {
            background: #f1f5f9;
            padding: 0.2rem 1.2rem;
            border-radius: 40px;
            font-weight: 600;
            font-size: 0.75rem;
            color: #0b1a33;
            border: 1px solid #e2e8f0;
            cursor: default;
        }
        .category-chip i {
            margin-right: 4px;
            color: #2563eb;
        }

        /* ===== FOOTER TOKO ===== */
        .footer-toko {
            margin-top: 1.5rem;
            background: #f8fafc;
            border-radius: 20px;
            padding: 1.2rem 1.5rem;
            display: flex;
            flex-wrap: wrap;
            justify-content: space-between;
            align-items: center;
            gap: 1rem;
            border: 1px solid #e9edf2;
        }
        .footer-toko .info-toko {
            display: flex;
            flex-wrap: wrap;
            gap: 1.2rem 2rem;
        }
        .footer-toko .info-toko div {
            display: flex;
            align-items: center;
            gap: 8px;
            font-size: 0.8rem;
            color: #1e293b;
        }
        .footer-toko .info-toko i {
            color: #2563eb;
            font-size: 1rem;
            width: 20px;
            text-align: center;
        }
        .footer-toko .info-toko strong {
            font-weight: 700;
            color: #0b1a33;
        }
        .footer-toko .copy {
            font-size: 0.7rem;
            color: #94a3b8;
        }

        /* ===== CART PAGE ===== */
        .cart-page {
            display: none;
            margin-top: 1rem;
        }
        .cart-page.active {
            display: block;
        }
        .cart-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1.2rem;
            flex-wrap: wrap;
            gap: 0.6rem;
        }
        .cart-header h2 {
            font-size: 1.4rem;
            color: #0b1a33;
        }
        .cart-header .btn-close-cart {
            background: #eef2f6;
            border: none;
            padding: 0.3rem 1.2rem;
            border-radius: 40px;
            font-weight: 600;
            cursor: pointer;
            font-size: 0.85rem;
        }
        .cart-header .btn-close-cart:hover {
            background: #d1d8e0;
        }

        .cart-items {
            display: flex;
            flex-direction: column;
            gap: 0.6rem;
            margin-bottom: 1.2rem;
        }
        .cart-item {
            background: #f8fafc;
            border-radius: 16px;
            padding: 0.8rem 1.2rem;
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 0.8rem;
            border: 1px solid #e9edf2;
        }
        .cart-item .item-info {
            display: flex;
            align-items: center;
            gap: 0.8rem;
            flex: 1;
            min-width: 160px;
        }
        .cart-item .item-info .icon {
            font-size: 1.4rem;
            color: #2563eb;
            background: #e9edf2;
            width: 42px;
            height: 42px;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 12px;
        }
        .cart-item .item-info .detail h4 {
            font-size: 0.85rem;
            color: #0b1a33;
        }
        .cart-item .item-info .detail .variant {
            font-size: 0.65rem;
            color: #64748b;
        }
        .cart-item .item-qty {
            display: flex;
            align-items: center;
            gap: 0.4rem;
        }
        .cart-item .item-qty button {
            background: #e9edf2;
            border: none;
            width: 24px;
            height: 24px;
            border-radius: 50%;
            font-weight: 700;
            cursor: pointer;
        }
        .cart-item .item-qty span {
            font-weight: 700;
            min-width: 20px;
            text-align: center;
        }
        .cart-item .item-price {
            font-weight: 700;
            color: #0b1a33;
            min-width: 80px;
            text-align: right;
            font-size: 0.9rem;
        }
        .cart-item .btn-remove {
            background: none;
            border: none;
            color: #ef4444;
            cursor: pointer;
        }

        .checkout-section {
            background: #f8fafc;
            border-radius: 20px;
            padding: 1.2rem;
            border: 1px solid #e9edf2;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 1.5rem;
        }
        .checkout-section .col {
            display: flex;
            flex-direction: column;
            gap: 0.8rem;
        }
        .checkout-section h4 {
            font-size: 0.85rem;
            color: #334155;
        }
        .checkout-section .total {
            font-size: 1.4rem;
            font-weight: 800;
            color: #0b1a33;
        }
        .payment-options {
            display: flex;
            flex-wrap: wrap;
            gap: 0.4rem;
        }
        .payment-options label {
            display: flex;
            align-items: center;
            gap: 4px;
            background: white;
            padding: 0.3rem 0.8rem;
            border-radius: 40px;
            border: 2px solid #e2e8f0;
            font-size: 0.7rem;
            font-weight: 600;
            cursor: pointer;
        }
        .payment-options label:hover {
            border-color: #94a3b8;
        }
        .payment-options input[type="radio"] {
            accent-color: #2563eb;
        }
        .payment-options label.selected {
            border-color: #2563eb;
            background: #2563eb10;
        }

        .saldo-section {
            background: white;
            border-radius: 16px;
            padding: 1rem;
            border: 2px solid #e2e8f0;
            margin-top: 0.2rem;
        }
        .saldo-section .saldo-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 0.6rem;
        }
        .saldo-section .saldo-label {
            font-size: 0.8rem;
            font-weight: 600;
            color: #475569;
        }
        .saldo-section .saldo-nominal {
            font-size: 1.2rem;
            font-weight: 800;
            color: #0b1a33;
        }
        .saldo-section .saldo-nominal.less {
            color: #ef4444;
        }
        .saldo-section .saldo-nominal.enough {
            color: #22c55e;
        }
        .saldo-section .btn-topup {
            background: #f59e0b;
            border: none;
            color: white;
            font-weight: 700;
            padding: 0.3rem 1.2rem;
            border-radius: 60px;
            font-size: 0.75rem;
            cursor: pointer;
            transition: 0.15s;
        }
        .saldo-section .btn-topup:hover {
            background: #d97706;
        }
        .topup-input-group {
            display: flex;
            gap: 0.5rem;
            margin-top: 0.5rem;
            align-items: center;
            flex-wrap: wrap;
        }
        .topup-input-group input {
            flex: 1;
            min-width: 120px;
            padding: 0.4rem 0.8rem;
            border: 1px solid #d1d8e0;
            border-radius: 30px;
            font-size: 0.85rem;
            outline: none;
        }
        .topup-input-group input:focus {
            border-color: #2563eb;
        }
        .topup-input-group .btn-topup-submit {
            background: #22c55e;
            border: none;
            color: white;
            font-weight: 700;
            padding: 0.4rem 1.2rem;
            border-radius: 60px;
            font-size: 0.75rem;
            cursor: pointer;
            transition: 0.15s;
        }
        .topup-input-group .btn-topup-submit:hover {
            background: #16a34a;
        }

        .btn-checkout {
            background: #2563eb;
            border: none;
            color: white;
            font-weight: 700;
            padding: 0.6rem 2rem;
            border-radius: 60px;
            font-size: 0.9rem;
            cursor: pointer;
            transition: 0.15s;
            width: fit-content;
        }
        .btn-checkout:hover {
            background: #1d4ed8;
        }
        .btn-checkout:disabled {
            opacity: 0.5;
            cursor: not-allowed;
        }
        .btn-checkout.insufficient {
            background: #ef4444;
        }
        .btn-checkout.insufficient:hover {
            background: #dc2626;
        }

        .cart-empty {
            text-align: center;
            padding: 2rem;
            color: #64748b;
        }
        .cart-empty i {
            font-size: 2.5rem;
            color: #cbd5e1;
            display: block;
            margin-bottom: 0.6rem;
        }
        .variant-selector {
            display: flex;
            gap: 0.3rem;
            flex-wrap: wrap;
            margin-top: 0.2rem;
        }
        .variant-selector select {
            background: white;
            border: 1px solid #d1d8e0;
            border-radius: 30px;
            padding: 0.1rem 0.6rem;
            font-size: 0.65rem;
            font-weight: 600;
            outline: none;
        }

        /* ===== LOGIN / REGISTER MODAL ===== */
        .login-overlay {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.65);
            z-index: 1000;
            justify-content: center;
            align-items: center;
        }
        .login-overlay.active {
            display: flex;
        }
        .login-modal {
            background: white;
            border-radius: 16px;
            padding: 2rem 2rem 1.8rem;
            max-width: 400px;
            width: 90%;
            text-align: center;
            box-shadow: 0 20px 40px rgba(0,0,0,0.3);
            animation: loginFade 0.25s ease;
            position: relative;
        }
        @keyframes loginFade {
            from {
                opacity: 0;
                transform: scale(0.95);
            }
            to {
                opacity: 1;
                transform: scale(1);
            }
        }
        .login-modal .logo {
            font-size: 2.2rem;
            font-weight: 800;
            color: #0b1a33;
            margin-bottom: 0.8rem;
        }
        .login-modal .logo i {
            color: #2563eb;
        }
        .login-modal .logo span {
            font-size: 0.75rem;
            font-weight: 400;
            color: #64748b;
            display: block;
            margin-top: -0.2rem;
        }
        .login-modal .tab-buttons {
            display: flex;
            gap: 0.5rem;
            margin-bottom: 1rem;
            background: #f1f5f9;
            border-radius: 12px;
            padding: 0.2rem;
        }
        .login-modal .tab-buttons button {
            flex: 1;
            padding: 0.4rem;
            border: none;
            border-radius: 10px;
            font-weight: 700;
            font-size: 0.85rem;
            cursor: pointer;
            background: transparent;
            color: #64748b;
            transition: 0.2s;
        }
        .login-modal .tab-buttons button.active {
            background: white;
            color: #0b1a33;
            box-shadow: 0 2px 8px rgba(0,0,0,0.06);
        }
        .login-modal .form-group {
            display: none;
            flex-direction: column;
            gap: 0.6rem;
        }
        .login-modal .form-group.active {
            display: flex;
        }
        .login-modal input {
            width: 100%;
            padding: 0.7rem 1rem;
            border: 1px solid #dbdfe6;
            border-radius: 8px;
            font-size: 0.85rem;
            background: #fafafa;
            outline: none;
            transition: 0.15s;
        }
        .login-modal input:focus {
            border-color: #2563eb;
            background: white;
        }
        .login-modal .submit-btn {
            width: 100%;
            padding: 0.6rem;
            background: #2563eb;
            color: white;
            border: none;
            border-radius: 8px;
            font-weight: 700;
            font-size: 0.95rem;
            cursor: pointer;
            transition: 0.15s;
            margin-top: 0.2rem;
        }
        .login-modal .submit-btn:hover {
            background: #1d4ed8;
        }
        .login-modal .submit-btn:disabled {
            opacity: 0.5;
            cursor: not-allowed;
        }
        .login-modal .divider {
            display: flex;
            align-items: center;
            gap: 1rem;
            margin: 0.8rem 0;
            color: #94a3b8;
            font-size: 0.75rem;
        }
        .login-modal .divider hr {
            flex: 1;
            border: none;
            border-top: 1px solid #dbdfe6;
        }
        .login-modal .demo-hint {
            font-size: 0.7rem;
            color: #94a3b8;
            margin-top: 0.4rem;
        }
        .login-modal .demo-hint strong {
            color: #2563eb;
            cursor: pointer;
        }
        .login-modal .close-login {
            position: absolute;
            top: 12px;
            right: 16px;
            background: none;
            border: none;
            font-size: 1.4rem;
            color: #94a3b8;
            cursor: pointer;
        }

        /* ===== WISHLIST PAGE ===== */
        .wishlist-page {
            display: none;
            margin-top: 1rem;
        }
        .wishlist-page.active {
            display: block;
        }
        .wishlist-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1.2rem;
            flex-wrap: wrap;
            gap: 0.6rem;
        }
        .wishlist-header h2 {
            font-size: 1.4rem;
            color: #0b1a33;
        }
        .wishlist-header .btn-close-wishlist {
            background: #eef2f6;
            border: none;
            padding: 0.3rem 1.2rem;
            border-radius: 40px;
            font-weight: 600;
            cursor: pointer;
            font-size: 0.85rem;
        }
        .wishlist-header .btn-close-wishlist:hover {
            background: #d1d8e0;
        }
        .wishlist-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
            gap: 1.2rem;
            margin-bottom: 1.5rem;
        }
        .wishlist-empty {
            text-align: center;
            padding: 2rem;
            color: #64748b;
        }
        .wishlist-empty i {
            font-size: 2.5rem;
            color: #cbd5e1;
            display: block;
            margin-bottom: 0.6rem;
        }

        /* ===== TESTIMONI & KOMENTAR ===== */
        .testimoni-section {
            margin: 1.5rem 0 2rem;
            background: #f8fafc;
            border-radius: 20px;
            padding: 1.2rem 1.5rem;
            border: 1px solid #e9edf2;
        }
        .testimoni-section h3 {
            font-size: 1rem;
            color: #0b1a33;
            margin-bottom: 0.8rem;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        .testimoni-section h3 i {
            color: #f59e0b;
        }
        .testimoni-list {
            display: flex;
            flex-direction: column;
            gap: 0.8rem;
            max-height: 300px;
            overflow-y: auto;
            padding-right: 0.5rem;
        }
        .testimoni-item {
            background: white;
            border-radius: 12px;
            padding: 0.8rem 1rem;
            border: 1px solid #e2e8f0;
        }
        .testimoni-item .user {
            font-weight: 700;
            color: #0b1a33;
            font-size: 0.85rem;
        }
        .testimoni-item .user i {
            color: #f59e0b;
            margin-right: 4px;
        }
        .testimoni-item .rating {
            color: #f59e0b;
            font-size: 0.75rem;
            margin-left: 0.3rem;
        }
        .testimoni-item .comment {
            font-size: 0.8rem;
            color: #1e293b;
            margin-top: 0.2rem;
        }
        .testimoni-item .product-ref {
            font-size: 0.65rem;
            color: #94a3b8;
            margin-top: 0.2rem;
        }
        .testimoni-item .date {
            font-size: 0.6rem;
            color: #94a3b8;
            float: right;
        }
        .testimoni-input {
            display: flex;
            gap: 0.6rem;
            margin-top: 1rem;
            flex-wrap: wrap;
        }
        .testimoni-input input,
        .testimoni-input select {
            padding: 0.4rem 0.8rem;
            border: 1px solid #d1d8e0;
            border-radius: 30px;
            font-size: 0.8rem;
            outline: none;
            background: white;
        }
        .testimoni-input input:focus,
        .testimoni-input select:focus {
            border-color: #2563eb;
        }
        .testimoni-input input[type="text"] {
            flex: 2;
            min-width: 150px;
        }
        .testimoni-input select {
            flex: 0.8;
            min-width: 120px;
        }
        .testimoni-input .btn-submit-testimoni {
            background: #2563eb;
            border: none;
            color: white;
            font-weight: 700;
            padding: 0.4rem 1.2rem;
            border-radius: 60px;
            font-size: 0.8rem;
            cursor: pointer;
            transition: 0.15s;
        }
        .testimoni-input .btn-submit-testimoni:hover {
            background: #1d4ed8;
        }

        /* ===== LIVE CHAT ===== */
        .chat-overlay {
            display: none;
            position: fixed;
            bottom: 90px;
            right: 30px;
            width: 360px;
            max-width: 90vw;
            background: white;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.2);
            border: 1px solid #e2e8f0;
            z-index: 1000;
            flex-direction: column;
            overflow: hidden;
            animation: chatFade 0.25s ease;
        }
        .chat-overlay.active {
            display: flex;
        }
        @keyframes chatFade {
            from {
                opacity: 0;
                transform: translateY(20px) scale(0.95);
            }
            to {
                opacity: 1;
                transform: translateY(0) scale(1);
            }
        }
        .chat-header {
            background: #0b1a33;
            color: white;
            padding: 0.8rem 1.2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .chat-header h4 {
            font-size: 0.9rem;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        .chat-header h4 i {
            color: #22c55e;
        }
        .chat-header .btn-close-chat {
            background: none;
            border: none;
            color: white;
            font-size: 1.2rem;
            cursor: pointer;
        }
        .chat-messages {
            padding: 1rem;
            max-height: 300px;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
            gap: 0.6rem;
            background: #f8fafc;
        }
        .chat-msg {
            padding: 0.5rem 0.8rem;
            border-radius: 12px;
            max-width: 85%;
            font-size: 0.8rem;
            line-height: 1.4;
        }
        .chat-msg.admin {
            background: #e9edf2;
            align-self: flex-start;
            color: #1e293b;
        }
        .chat-msg.admin .sender {
            font-weight: 700;
            color: #2563eb;
            font-size: 0.65rem;
        }
        .chat-msg.user {
            background: #2563eb;
            color: white;
            align-self: flex-end;
        }
        .chat-msg .time {
            font-size: 0.55rem;
            opacity: 0.6;
            margin-top: 0.2rem;
            display: block;
        }
        .chat-input-group {
            display: flex;
            padding: 0.6rem 1rem;
            gap: 0.5rem;
            border-top: 1px solid #e2e8f0;
            background: white;
        }
        .chat-input-group input {
            flex: 1;
            padding: 0.5rem 0.8rem;
            border: 1px solid #d1d8e0;
            border-radius: 30px;
            font-size: 0.8rem;
            outline: none;
        }
        .chat-input-group input:focus {
            border-color: #2563eb;
        }
        .chat-input-group .btn-send-chat {
            background: #2563eb;
            border: none;
            color: white;
            padding: 0.4rem 1rem;
            border-radius: 30px;
            font-weight: 700;
            font-size: 0.8rem;
            cursor: pointer;
            transition: 0.15s;
        }
        .chat-input-group .btn-send-chat:hover {
            background: #1d4ed8;
        }
        .chat-bubble {
            position: fixed;
            bottom: 30px;
            right: 30px;
            background: #2563eb;
            color: white;
            width: 60px;
            height: 60px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.8rem;
            cursor: pointer;
            box-shadow: 0 8px 24px rgba(37,99,235,0.4);
            z-index: 999;
            transition: 0.2s;
            border: none;
        }
        .chat-bubble:hover {
            transform: scale(1.05);
        }
        .chat-bubble .badge-chat {
            position: absolute;
            top: -4px;
            right: -4px;
            background: #ef4444;
            color: white;
            border-radius: 50%;
            width: 22px;
            height: 22px;
            font-size: 0.65rem;
            font-weight: 700;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        /* ===== TOAST ===== */
        .toast-message {
            position: fixed;
            bottom: 100px;
            left: 50%;
            transform: translateX(-50%);
            background: #0b1a33;
            color: white;
            padding: 0.6rem 1.8rem;
            border-radius: 80px;
            font-weight: 600;
            font-size: 0.85rem;
            box-shadow: 0 12px 30px rgba(0,0,0,0.2);
            display: none;
            z-index: 999;
            border: 1px solid #ffffff30;
        }
        .toast-message i {
            margin-right: 8px;
            color: #60a5fa;
        }

        /* ===== RESPONSIVE ===== */
        @media (max-width: 850px) {
            .main-grid {
                grid-template-columns: 1fr;
            }
            .sidebar {
                display: none;
            }
            .top-header {
                font-size: 0.65rem;
                padding: 0.3rem 1rem;
            }
            .main-header {
                padding: 0.6rem 1rem;
                flex-wrap: wrap;
            }
            .main-header .search-box {
                order: 3;
                flex-basis: 100%;
                max-width: 100%;
            }
            .checkout-section {
                grid-template-columns: 1fr;
                gap: 1rem;
            }
            .cart-item {
                flex-direction: column;
                align-items: stretch;
            }
            .cart-item .item-price {
                text-align: left;
            }
            .chat-overlay {
                right: 10px;
                width: 95vw;
                bottom: 80px;
            }
            .chat-bubble {
                width: 50px;
                height: 50px;
                font-size: 1.4rem;
                bottom: 20px;
                right: 20px;
            }
        }
        @media (max-width: 480px) {
            .main-header .brand h1 {
                font-size: 1.3rem;
            }
            .product-grid {
                grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
            }
            .service-row {
                grid-template-columns: 1fr 1fr;
            }
        }
    </style>
</head>
<body>

    <!-- ===== TOP HEADER ===== -->
    <div class="top-header">
        <div class="left">
            <a href="#"><i class="fas fa-phone-alt"></i> 0819-1597-4475</a>
            <a href="#"><i class="fas fa-envelope"></i> cs@buygadget.co.id</a>
        </div>
        <div class="right">
            <a href="#" id="loginNavBtn"><i class="fas fa-user"></i> Login</a>
            <a href="#" id="registerNavBtn">Register</a>
            <a href="#" id="wishlistNavBtn"><i class="fas fa-heart"></i> Wishlist</a>
            <a href="#" id="myAccountNavBtn"><i class="fas fa-user-cog"></i> My Account</a>
        </div>
    </div>

    <!-- ===== MAIN HEADER ===== -->
    <div class="main-header">
        <div class="brand">
            <h1><i class="fas fa-laptop"></i> BuyGadget</h1>
            <span>by Sabrina</span>
        </div>
        <div class="search-box">
            <i class="fas fa-search"></i>
            <input type="text" placeholder="Cari gadget...">
        </div>
        <div class="cart-icon" id="cartIcon">
            <i class="fas fa-shopping-cart"></i>
            <span class="badge" id="cartCount">0</span>
            <span style="font-size:0.8rem;font-weight:600;">Keranjang</span>
        </div>
    </div>

    <!-- ===== CONTAINER ===== -->
    <div class="container">

        <!-- ===== MAIN GRID ===== -->
        <div class="main-grid" id="mainGrid">
            <!-- SIDEBAR -->
            <div class="sidebar">
                <h3><i class="fas fa-th-list"></i> ALL DEPARTMENTS</h3>
                <ul>
                    <li><i class="fas fa-mobile-alt"></i> Samsung</li>
                    <li><i class="fas fa-mobile-alt"></i> Oppo</li>
                    <li><i class="fas fa-mobile-alt"></i> Vivo</li>
                    <li><i class="fas fa-tablet-alt"></i> Xiaomi</li>
                    <li><i class="fas fa-mobile-alt"></i> Nokia</li>
                    <li><i class="fas fa-mobile-alt"></i> iPhone</li>
                    <li><i class="fas fa-mobile-alt"></i> Realme</li>
                    <li><i class="fas fa-laptop"></i> Advan</li>
                    <li><i class="fas fa-mobile-alt"></i> Infinix</li>
                    <li><i class="fas fa-headphones"></i> Aksesoris</li>
                </ul>
            </div>

            <!-- CONTENT -->
            <div id="productContent">
                <!-- SERVICE ROW -->
                <div class="service-row">
                    <div class="service-item"><i class="fas fa-truck"></i><div><strong>Free Ongkir</strong>Area Mataram & sekitarnya</div></div>
                    <div class="service-item"><i class="fas fa-shield-alt"></i><div><strong>Garansi Resmi</strong>Setiap produk kami</div></div>
                    <div class="service-item"><i class="fas fa-lock"></i><div><strong>Belanja Aman</strong>Transfer manual • bank</div></div>
                    <div class="service-item" id="fullSupportBtn"><i class="fas fa-headset"></i><div><strong>Full Support CS</strong>Pertanyaan? siap membantu</div></div>
                </div>

                <!-- TESTIMONI SECTION -->
                <div class="testimoni-section" id="testimoniSection">
                    <h3><i class="fas fa-star"></i> Testimoni & Komentar Pembeli</h3>
                    <div class="testimoni-list" id="testimoniList">
                        <!-- akan diisi JS -->
                    </div>
                    <div class="testimoni-input">
                        <input type="text" id="testimoniNama" placeholder="Nama Anda" value="Budi">
                        <select id="testimoniProduk">
                            <option value="iPhone 15 Pro">iPhone 15 Pro</option>
                            <option value="Samsung Galaxy S24">Samsung Galaxy S24</option>
                            <option value="Oppo Find X7 Ultra">Oppo Find X7 Ultra</option>
                            <option value="Xiaomi 14 Pro">Xiaomi 14 Pro</option>
                            <option value="MacBook Air M3">MacBook Air M3</option>
                            <option value="ASUS ROG Zephyrus G16">ASUS ROG Zephyrus G16</option>
                        </select>
                        <input type="text" id="testimoniKomentar" placeholder="Tulis komentar Anda..." value="Produknya bagus banget!">
                        <select id="testimoniRating">
                            <option value="5">⭐⭐⭐⭐⭐</option>
                            <option value="4">⭐⭐⭐⭐</option>
                            <option value="3">⭐⭐⭐</option>
                            <option value="2">⭐⭐</option>
                            <option value="1">⭐</option>
                        </select>
                        <button class="btn-submit-testimoni" id="submitTestimoniBtn"><i class="fas fa-paper-plane"></i> Kirim</button>
                    </div>
                </div>

                <!-- PRODUCT GRID -->
                <div style="display:flex;justify-content:space-between;align-items:baseline;margin-bottom:0.5rem;">
                    <h3 style="font-weight:700;color:#0b1a33;font-size:1.1rem;"><i class="fas fa-microchip"></i> Pilihan Gadget</h3>
                    <span style="font-size:0.7rem;color:#64748b;">12 produk</span>
                </div>
                <div class="product-grid" id="productGrid"></div>

                <!-- TOP CATEGORIES -->
                <div class="top-categories">
                    <span class="label"><i class="fas fa-star"></i> TOP CATEGORIES</span>
                    <span class="category-chip"><i class="fas fa-mobile-alt"></i> Samsung</span>
                    <span class="category-chip"><i class="fab fa-apple"></i> iPhone</span>
                    <span class="category-chip"><i class="fas fa-mobile-alt"></i> Oppo</span>
                    <span class="category-chip"><i class="fas fa-mobile-alt"></i> Nokia</span>
                    <span class="category-chip"><i class="fas fa-mobile-alt"></i> Realme</span>
                </div>
            </div>
        </div>

        <!-- ===== CART PAGE ===== -->
        <div class="cart-page" id="cartPage">
            <div class="cart-header">
                <h2><i class="fas fa-shopping-cart"></i> Keranjang Belanja</h2>
                <button class="btn-close-cart" id="closeCartBtn"><i class="fas fa-arrow-left"></i> Kembali Belanja</button>
            </div>
            <div id="cartItemsContainer"></div>
            <div class="checkout-section" id="checkoutSection">
                <div class="col">
                    <h4><i class="fas fa-credit-card"></i> Metode Pembayaran</h4>
                    <div class="payment-options" id="paymentOptions">
                        <label><input type="radio" name="payment" value="Saldo" checked> <i class="fas fa-wallet"></i> Saldo</label>
                        <label><input type="radio" name="payment" value="BCA"> <i class="fas fa-university"></i> BCA</label>
                        <label><input type="radio" name="payment" value="Mandiri"> <i class="fas fa-university"></i> Mandiri</label>
                        <label><input type="radio" name="payment" value="BNI"> <i class="fas fa-university"></i> BNI</label>
                        <label><input type="radio" name="payment" value="QRIS"> <i class="fas fa-qrcode"></i> QRIS</label>
                        <label><input type="radio" name="payment" value="OVO"> <i class="fas fa-wallet"></i> OVO</label>
                        <label><input type="radio" name="payment" value="ShopeePay"> <i class="fas fa-wallet"></i> ShopeePay</label>
                        <label><input type="radio" name="payment" value="COD"> <i class="fas fa-hand-holding-usd"></i> COD</label>
                    </div>
                    <div class="saldo-section" id="saldoSection">
                        <div class="saldo-row">
                            <span class="saldo-label"><i class="fas fa-wallet"></i> Saldo Anda</span>
                            <span class="saldo-nominal" id="saldoDisplay">Rp 0</span>
                        </div>
                        <div class="topup-input-group">
                            <input type="number" id="topupInput" placeholder="Jumlah topup (Rp)" min="10000" step="10000">
                            <button class="btn-topup-submit" id="topupBtn"><i class="fas fa-plus-circle"></i> Topup</button>
                        </div>
                        <div style="font-size:0.65rem;color:#94a3b8;margin-top:0.3rem;">
                            <i class="fas fa-info-circle"></i> Minimal topup Rp 10.000
                        </div>
                    </div>
                </div>
                <div class="col">
                    <h4>Ringkasan</h4>
                    <div style="display:flex;justify-content:space-between;font-size:0.85rem;">
                        <span>Total Item:</span>
                        <span id="cartTotalItems">0</span>
                    </div>
                    <div style="display:flex;justify-content:space-between;font-size:0.85rem;">
                        <span>Ongkir:</span>
                        <span id="cartOngkir">Gratis</span>
                    </div>
                    <div style="display:flex;justify-content:space-between;font-size:1.3rem;font-weight:800;color:#0b1a33;border-top:2px solid #e2e8f0;padding-top:0.5rem;">
                        <span>Total:</span>
                        <span id="cartTotalPrice">Rp 0</span>
                    </div>
                    <button class="btn-checkout" id="checkoutBtn"><i class="fas fa-check-circle"></i> Bayar Sekarang</button>
                    <div style="font-size:0.65rem;color:#94a3b8;margin-top:0.2rem;">
                        <i class="fas fa-lock"></i> Login diperlukan untuk checkout
                    </div>
                </div>
            </div>
        </div>

        <!-- ===== WISHLIST PAGE ===== -->
        <div class="wishlist-page" id="wishlistPage">
            <div class="wishlist-header">
                <h2><i class="fas fa-heart" style="color:#ef4444;"></i> Wishlist</h2>
                <button class="btn-close-wishlist" id="closeWishlistBtn"><i class="fas fa-arrow-left"></i> Kembali Belanja</button>
            </div>
            <div id="wishlistContainer">
                <!-- akan diisi JS -->
            </div>
        </div>

        <!-- ===== FOOTER ===== -->
        <div class="footer-toko">
            <div class="info-toko">
                <div><i class="fas fa-map-marker-alt"></i> <strong>Alamat:</strong> Jl. Gadget Raya No. 88, Mataram, NTB 83115</div>
                <div><i class="fas fa-phone-alt"></i> <strong>Telepon:</strong> (0370) 1234-5678</div>
                <div><i class="fas fa-envelope"></i> <strong>Email:</strong> cs@buygadget.co.id</div>
            </div>
            <div class="copy">
                <i class="fas fa-store"></i> BuyGadget by Sabrina
            </div>
        </div>
        <div style="text-align:center;font-size:0.7rem;color:#94a3b8;padding-top:0.8rem;border-top:1px solid #e9edf2;margin-top:0.8rem;">
            <i class="fas fa-shopping-bag"></i> Toko Gadget Terpercaya — spesifikasi lengkap & harga terbaik
        </div>
    </div>

    <!-- ===== LOGIN / REGISTER MODAL ===== -->
    <div class="login-overlay" id="loginOverlay">
        <div class="login-modal">
            <button class="close-login" id="closeLoginBtn"><i class="fas fa-times"></i></button>
            <div class="logo">
                <i class="fas fa-laptop"></i> BuyGadget
                <span>by Sabrina</span>
            </div>
            <div class="tab-buttons">
                <button class="active" data-tab="login">Login</button>
                <button data-tab="register">Register</button>
            </div>
            <div class="form-group active" id="loginForm">
                <input type="text" id="loginUsername" placeholder="Username atau email" value="sabrina">
                <input type="password" id="loginPassword" placeholder="Password" value="123456">
                <button class="submit-btn" id="loginBtn"><i class="fas fa-sign-in-alt"></i> Masuk</button>
            </div>
            <div class="form-group" id="registerForm">
                <input type="text" id="regUsername" placeholder="Username" value="sabrina_new">
                <input type="email" id="regEmail" placeholder="Email" value="sabrina@email.com">
                <input type="password" id="regPassword" placeholder="Password" value="123456">
                <input type="password" id="regConfirm" placeholder="Konfirmasi Password" value="123456">
                <button class="submit-btn" id="registerBtn"><i class="fas fa-user-plus"></i> Daftar</button>
            </div>
            <div class="demo-hint">
                <strong>✨ Demo:</strong> Login dengan username: sabrina / password: 123456
            </div>
        </div>
    </div>

    <!-- ===== LIVE CHAT ===== -->
    <button class="chat-bubble" id="chatBubble">
        <i class="fas fa-comment-dots"></i>
        <span class="badge-chat" id="chatBadge">1</span>
    </button>
    <div class="chat-overlay" id="chatOverlay">
        <div class="chat-header">
            <h4><i class="fas fa-circle" style="color:#22c55e;font-size:0.6rem;"></i> CS BuyGadget</h4>
            <button class="btn-close-chat" id="closeChatBtn"><i class="fas fa-times"></i></button>
        </div>
        <div class="chat-messages" id="chatMessages">
            <div class="chat-msg admin">
                <span class="sender">👤 Admin</span>
                <p>Halo! Selamat datang di BuyGadget. Ada yang bisa saya bantu? 😊</p>
                <span class="time">10:00</span>
            </div>
        </div>
        <div class="chat-input-group">
            <input type="text" id="chatInput" placeholder="Tulis pesan...">
            <button class="btn-send-chat" id="sendChatBtn"><i class="fas fa-paper-plane"></i></button>
        </div>
    </div>

    <!-- ===== TOAST ===== -->
    <div id="toast" class="toast-message"><i class="fas fa-check-circle"></i> <span id="toastText">Berhasil!</span></div>

    <script>
        (function() {
            // ===== DATA PRODUK =====
            const products = [{
                id: 1,
                name: 'iPhone 15 Pro',
                brand: 'Apple',
                basePrice: 15999000,
                spec: 'A17 Pro · 48MP · 8GB RAM · 3200 mAh · 6.1" OLED',
                icon: 'fa-mobile-alt',
                colors: ['Hitam', 'Putih', 'Biru', 'Titanium'],
                storages: [
                    { size: '128GB', price: 0 },
                    { size: '256GB', price: 1500000 },
                    { size: '512GB', price: 3500000 }
                ]
            }, {
                id: 2,
                name: 'Samsung Galaxy S24',
                brand: 'Samsung',
                basePrice: 13499000,
                spec: 'Snapdragon 8 Gen 3 · 50MP · 4000 mAh · 6.2" AMOLED',
                icon: 'fa-mobile-alt',
                colors: ['Hitam', 'Putih', 'Ungu', 'Hijau'],
                storages: [
                    { size: '128GB', price: 0 },
                    { size: '256GB', price: 1200000 },
                    { size: '512GB', price: 3000000 }
                ]
            }, {
                id: 3,
                name: 'Oppo Find X7 Ultra',
                brand: 'Oppo',
                basePrice: 12499000,
                spec: 'Dimensity 9300 · 50MP · 5000 mAh · 100W · 6.82" AMOLED',
                icon: 'fa-mobile-alt',
                colors: ['Hitam', 'Putih', 'Merah'],
                storages: [
                    { size: '256GB', price: 0 },
                    { size: '512GB', price: 2000000 }
                ]
            }, {
                id: 4,
                name: 'Xiaomi 14 Pro',
                brand: 'Xiaomi',
                basePrice: 10999000,
                spec: 'Snapdragon 8 Gen 3 · 50MP · 4880 mAh · 120W · 6.73" AMOLED',
                icon: 'fa-mobile-alt',
                colors: ['Hitam', 'Putih', 'Hijau'],
                storages: [
                    { size: '256GB', price: 0 },
                    { size: '512GB', price: 1500000 },
                    { size: '1TB', price: 3500000 }
                ]
            }, {
                id: 5,
                name: 'Vivo X100 Pro',
                brand: 'Vivo',
                basePrice: 11499000,
                spec: 'Dimensity 9300 · 50MP ZEISS · 5400 mAh · 100W · 6.78" AMOLED',
                icon: 'fa-mobile-alt',
                colors: ['Hitam', 'Biru', 'Oranye'],
                storages: [
                    { size: '256GB', price: 0 },
                    { size: '512GB', price: 1800000 }
                ]
            }, {
                id: 6,
                name: 'Realme GT 5 Pro',
                brand: 'Realme',
                basePrice: 6999000,
                spec: 'Snapdragon 8 Gen 2 · 50MP · 5000 mAh · 100W · 6.78" AMOLED 144Hz',
                icon: 'fa-mobile-alt',
                colors: ['Hitam', 'Putih', 'Emas'],
                storages: [
                    { size: '128GB', price: 0 },
                    { size: '256GB', price: 800000 },
                    { size: '512GB', price: 2000000 }
                ]
            }, {
                id: 7,
                name: 'iPad Air M2',
                brand: 'Apple',
                basePrice: 10999000,
                spec: 'M2 chip · 10.9" Liquid Retina · 8GB RAM · iPadOS 17',
                icon: 'fa-tablet-alt',
                colors: ['Abu-abu', 'Putih', 'Biru', 'Merah'],
                storages: [
                    { size: '64GB', price: 0 },
                    { size: '128GB', price: 1200000 },
                    { size: '256GB', price: 2800000 }
                ]
            }, {
                id: 8,
                name: 'Samsung Tab S9 FE',
                brand: 'Samsung',
                basePrice: 6999000,
                spec: 'Exynos 1380 · 10.9" 90Hz · S Pen · 8000 mAh · Android 13',
                icon: 'fa-tablet-alt',
                colors: ['Hitam', 'Putih', 'Hijau'],
                storages: [
                    { size: '128GB', price: 0 },
                    { size: '256GB', price: 1000000 }
                ]
            }, {
                id: 9,
                name: 'MacBook Air M3',
                brand: 'Apple',
                basePrice: 16999000,
                spec: 'M3 chip · 13.6" Liquid Retina · 16GB · 18 jam baterai · macOS Sonoma',
                icon: 'fa-laptop',
                colors: ['Silver', 'Space Gray', 'Gold', 'Midnight'],
                storages: [
                    { size: '256GB', price: 0 },
                    { size: '512GB', price: 2000000 },
                    { size: '1TB', price: 4500000 }
                ]
            }, {
                id: 10,
                name: 'ASUS ROG Zephyrus G16',
                brand: 'ASUS',
                basePrice: 21999000,
                spec: 'Intel Ultra 9 · RTX 4060 · 16" 240Hz · 16GB DDR5 · 90Wh',
                icon: 'fa-laptop',
                colors: ['Hitam', 'Putih'],
                storages: [
                    { size: '512GB', price: 0 },
                    { size: '1TB', price: 1500000 },
                    { size: '2TB', price: 3500000 }
                ]
            }, {
                id: 11,
                name: 'Apple Watch Series 9',
                brand: 'Apple',
                basePrice: 5499000,
                spec: 'S9 chip · 45mm · Always-On Retina · GPS · 18 jam baterai',
                icon: 'fa-clock',
                colors: ['Hitam', 'Putih', 'Merah', 'Biru'],
                storages: [
                    { size: '32GB', price: 0 }
                ]
            }, {
                id: 12,
                name: 'Samsung Galaxy Buds FE',
                brand: 'Samsung',
                basePrice: 1399000,
                spec: 'ANC · 8.5 jam baterai · Bluetooth 5.3 · USB-C · IPX2',
                icon: 'fa-headphones',
                colors: ['Hitam', 'Putih', 'Ungu'],
                storages: [
                    { size: 'N/A', price: 0 }
                ]
            }];

            // ===== DATA TESTIMONI AWAL =====
            let testimonials = [
                { nama: 'Andi', produk: 'iPhone 15 Pro', komentar: 'Kamera mantap banget! Puas banget.', rating: 5,
                date: '2024-01-15' },
                { nama: 'Siti', produk: 'Samsung Galaxy S24', komentar: 'Baterai tahan seharian, layar bening.',
                rating: 4, date: '2024-01-20' },
                { nama: 'Rudi', produk: 'MacBook Air M3', komentar: 'Ringan dan cepat, cocok untuk kerja.',
                rating: 5, date: '2024-02-01' },
                { nama: 'Dewi', produk: 'Oppo Find X7 Ultra', komentar: 'Charging super cepat!', rating: 5,
                date: '2024-02-10' },
                { nama: 'Budi', produk: 'ASUS ROG Zephyrus G16', komentar: 'Gaming laptop terbaik!', rating: 5,
                date: '2024-02-15' }
            ];

            // ===== STATE =====
            let cart = [];
            let wishlist = [];
            let isLoggedIn = false;
            let saldo = 150000;
            let currentUser = '';

            // ===== DOM REFS =====
            const grid = document.getElementById('productGrid');
            const cartBadge = document.getElementById('cartCount');
            const cartIcon = document.getElementById('cartIcon');
            const cartPage = document.getElementById('cartPage');
            const wishlistPage = document.getElementById('wishlistPage');
            const productContent = document.getElementById('productContent');
            const mainGrid = document.getElementById('mainGrid');
            const closeCartBtn = document.getElementById('closeCartBtn');
            const closeWishlistBtn = document.getElementById('closeWishlistBtn');
            const cartItemsContainer = document.getElementById('cartItemsContainer');
            const wishlistContainer = document.getElementById('wishlistContainer');
            const cartTotalItems = document.getElementById('cartTotalItems');
            const cartTotalPrice = document.getElementById('cartTotalPrice');
            const checkoutBtn = document.getElementById('checkoutBtn');
            const toast = document.getElementById('toast');
            const toastText = document.getElementById('toastText');
            const loginOverlay = document.getElementById('loginOverlay');
            const loginBtn = document.getElementById('loginBtn');
            const registerBtn = document.getElementById('registerBtn');
            const closeLoginBtn = document.getElementById('closeLoginBtn');
            const loginNavBtn = document.getElementById('loginNavBtn');
            const registerNavBtn = document.getElementById('registerNavBtn');
            const wishlistNavBtn = document.getElementById('wishlistNavBtn');
            const loginUsername = document.getElementById('loginUsername');
            const loginPassword = document.getElementById('loginPassword');
            const regUsername = document.getElementById('regUsername');
            const regEmail = document.getElementById('regEmail');
            const regPassword = document.getElementById('regPassword');
            const regConfirm = document.getElementById('regConfirm');
            const saldoDisplay = document.getElementById('saldoDisplay');
            const topupInput = document.getElementById('topupInput');
            const topupBtn = document.getElementById('topupBtn');
            const testimoniList = document.getElementById('testimoniList');
            const submitTestimoniBtn = document.getElementById('submitTestimoniBtn');
            const testimoniNama = document.getElementById('testimoniNama');
            const testimoniProduk = document.getElementById('testimoniProduk');
            const testimoniKomentar = document.getElementById('testimoniKomentar');
            const testimoniRating = document.getElementById('testimoniRating');
            const chatBubble = document.getElementById('chatBubble');
            const chatOverlay = document.getElementById('chatOverlay');
            const closeChatBtn = document.getElementById('closeChatBtn');
            const chatMessages = document.getElementById('chatMessages');
            const chatInput = document.getElementById('chatInput');
            const sendChatBtn = document.getElementById('sendChatBtn');
            const chatBadge = document.getElementById('chatBadge');
            const fullSupportBtn = document.getElementById('fullSupportBtn');

            let chatCount = 1;
            let isChatOpen = false;

            // ===== FUNGSI HARGA =====
            function getPriceForStorage(product, storageSize) {
                const storage = product.storages.find(s => s.size === storageSize);
                return product.basePrice + (storage ? storage.price : 0);
            }

            // ===== RENDER PRODUK =====
            function renderProducts() {
                grid.innerHTML = '';
                products.forEach(p => {
                    const defaultStorage = p.storages[0].size;
                    const price = getPriceForStorage(p, defaultStorage);
                    const isWishlisted = wishlist.some(w => w.id === p.id);
                    const card = document.createElement('div');
                    card.className = 'product-card';
                    card.innerHTML = `
                        <span class="brand-tag">${p.brand}</span>
                        <div class="product-icon"><i class="fas ${p.icon}"></i></div>
                        <h4>${p.name}</h4>
                        <div class="spec">${p.spec}</div>
                        <div class="price">Rp ${price.toLocaleString('id-ID')}</div>
                        <div class="btn-actions">
                            <button class="btn-buy" data-id="${p.id}"><i class="fas fa-cart-plus"></i> BELI</button>
                            <button class="btn-wishlist ${isWishlisted ? 'active' : ''}" data-id="${p.id}"><i class="fas fa-heart"></i></button>
                        </div>
                    `;
                    grid.appendChild(card);
                });

                document.querySelectorAll('.btn-buy').forEach(btn => {
                    btn.addEventListener('click', function() {
                        const id = parseInt(this.dataset.id);
                        const product = products.find(p => p.id === id);
                        if (product) {
                            const defaultColor = product.colors ? product.colors[0] : 'N/A';
                            const defaultStorage = product.storages[0].size;
                            addToCart(product.id, defaultColor, defaultStorage, 1);
                            showToast(`✅ ${product.name} ditambahkan ke keranjang!`);
                        }
                    });
                });

                document.querySelectorAll('.btn-wishlist').forEach(btn => {
                    btn.addEventListener('click', function() {
                        const id = parseInt(this.dataset.id);
                        toggleWishlist(id);
                    });
                });
            }

            // ===== WISHLIST =====
            function toggleWishlist(productId) {
                const index = wishlist.findIndex(w => w.id === productId);
                if (index !== -1) {
                    wishlist.splice(index, 1);
                    showToast('💔 Dihapus dari wishlist');
                } else {
                    const product = products.find(p => p.id === productId);
                    if (product) {
                        wishlist.push({ id: product.id, name: product.name, brand: product.brand, icon: product.icon,
                            price: product.basePrice });
                        showToast(`❤️ ${product.name} ditambahkan ke wishlist!`);
                    }
                }
                renderProducts();
                renderWishlist();
            }

            function renderWishlist() {
                if (wishlist.length === 0) {
                    wishlistContainer.innerHTML = `
                        <div class="wishlist-empty">
                            <i class="fas fa-heart" style="color:#cbd5e1;"></i>
                            <p>Wishlist kosong</p>
                            <p style="font-size:0.8rem;">Tambahkan produk favoritmu!</p>
                        </div>
                    `;
                    return;
                }
                let html = '<div class="wishlist-grid">';
                wishlist.forEach(w => {
                    html += `
                        <div class="product-card">
                            <span class="brand-tag">${w.brand}</span>
                            <div class="product-icon"><i class="fas ${w.icon}"></i></div>
                            <h4>${w.name}</h4>
                            <div class="price">Rp ${w.price.toLocaleString('id-ID')}</div>
                            <button class="btn-buy" onclick="addWishlistToCart(${w.id})" style="background:#2563eb;border:none;color:white;font-weight:700;padding:0.3rem 1.2rem;border-radius:60px;font-size:0.7rem;cursor:pointer;width:100%;margin-top:0.3rem;">
                                <i class="fas fa-cart-plus"></i> Masukkan ke Keranjang
                            </button>
                        </div>
                    `;
                });
                html += '</div>';
                wishlistContainer.innerHTML = html;
            }

            window.addWishlistToCart = function(productId) {
                const product = products.find(p => p.id === productId);
                if (product) {
                    const defaultColor = product.colors ? product.colors[0] : 'N/A';
                    const defaultStorage = product.storages[0].size;
                    addToCart(product.id, defaultColor, defaultStorage, 1);
                    showToast(`✅ ${product.name} ditambahkan ke keranjang!`);
                }
            };

            // ===== KERANJANG =====
            function addToCart(productId, color, storage, qty) {
                const existing = cart.find(item => item.productId === productId && item.color === color && item.storage ===
                storage);
                if (existing) {
                    existing.qty += qty;
                } else {
                    cart.push({ productId, color, storage, qty });
                }
                updateCartUI();
            }

            function removeFromCart(index) {
                cart.splice(index, 1);
                updateCartUI();
            }

            function updateQty(index, delta) {
                if (cart[index]) {
                    cart[index].qty = Math.max(1, cart[index].qty + delta);
                    updateCartUI();
                }
            }

            function getProduct(id) {
                return products.find(p => p.id === id);
            }

            function getCartTotal() {
                let total = 0,
                    items = 0;
                cart.forEach(item => {
                    const product = getProduct(item.productId);
                    if (product) {
                        const price = getPriceForStorage(product, item.storage);
                        total += price * item.qty;
                        items += item.qty;
                    }
                });
                return { total, items };
            }

            function updateSaldoDisplay() {
                saldoDisplay.textContent = `Rp ${saldo.toLocaleString('id-ID')}`;
                updateCheckoutButton();
            }

            function updateCheckoutButton() {
                const { total } = getCartTotal();
                if (isLoggedIn && cart.length > 0) {
                    checkoutBtn.disabled = false;
                    if (saldo >= total) {
                        checkoutBtn.textContent = '✅ Bayar dengan Saldo';
                        checkoutBtn.className = 'btn-checkout';
                    } else {
                        checkoutBtn.textContent = '⚠️ Saldo tidak cukup';
                        checkoutBtn.className = 'btn-checkout insufficient';
                    }
                } else {
                    checkoutBtn.disabled = true;
                    checkoutBtn.textContent = '🔒 Login untuk bayar';
                    checkoutBtn.className = 'btn-checkout';
                }
            }

            function updateCartUI() {
                const { total, items } = getCartTotal();
                cartBadge.textContent = items;

                if (cart.length === 0) {
                    cartItemsContainer.innerHTML = `
                        <div class="cart-empty">
                            <i class="fas fa-shopping-bag"></i>
                            <p>Keranjang belanja kosong</p>
                            <p style="font-size:0.8rem;">Yuk, belanja gadget favoritmu!</p>
                        </div>
                    `;
                    cartTotalItems.textContent = '0';
                    cartTotalPrice.textContent = 'Rp 0';
                    updateCheckoutButton();
                    return;
                }

                let html = '<div class="cart-items">';
                cart.forEach((item, idx) => {
                    const product = getProduct(item.productId);
                    if (!product) return;
                    const price = getPriceForStorage(product, item.storage);
                    const subtotal = price * item.qty;
                    html += `
                        <div class="cart-item">
                            <div class="item-info">
                                <div class="icon"><i class="fas ${product.icon}"></i></div>
                                <div class="detail">
                                    <h4>${product.name}</h4>
                                    <div class="variant">
                                        <span style="background:#e9edf2;padding:0.1rem 0.5rem;border-radius:20px;font-size:0.6rem;">${item.color}</span>
                                        <span style="background:#e9edf2;padding:0.1rem 0.5rem;border-radius:20px;font-size:0.6rem;">${item.storage}</span>
                                    </div>
                                    <div class="variant-selector">
                                        <select onchange="changeCartVariant(${idx}, 'color', this.value)">
                                            ${product.colors ? product.colors.map(c => `<option value="${c}" ${c === item.color ? 'selected' : ''}>${c}</option>`).join('') : '<option>N/A</option>'}
                                        </select>
                                        <select onchange="changeCartVariant(${idx}, 'storage', this.value)">
                                            ${product.storages.map(s => `<option value="${s.size}" ${s.size === item.storage ? 'selected' : ''}>${s.size}</option>`).join('')}
                                        </select>
                                    </div>
                                </div>
                            </div>
                            <div class="item-qty">
                                <button onclick="updateQtyCart(${idx}, -1)">−</button>
                                <span>${item.qty}</span>
                                <button onclick="updateQtyCart(${idx}, 1)">+</button>
                            </div>
                            <div class="item-price">Rp ${subtotal.toLocaleString('id-ID')}</div>
                            <button class="btn-remove" onclick="removeCartItem(${idx})"><i class="fas fa-trash-alt"></i></button>
                        </div>
                    `;
                });
                html += '</div>';
                cartItemsContainer.innerHTML = html;

                cartTotalItems.textContent = items;
                cartTotalPrice.textContent = `Rp ${total.toLocaleString('id-ID')}`;
                updateCheckoutButton();
            }

            // ===== FUNGSI GLOBAL UNTUK ONCLICK =====
            window.removeCartItem = function(index) { removeFromCart(index); };
            window.updateQtyCart = function(index, delta) { updateQty(index, delta); };
            window.changeCartVariant = function(index, type, value) {
                if (cart[index]) {
                    if (type === 'color') cart[index].color = value;
                    else if (type === 'storage') cart[index].storage = value;
                    updateCartUI();
                }
            };

            // ===== TOGGLE CART =====
            function showCartPage() {
                cartPage.classList.add('active');
                wishlistPage.classList.remove('active');
                mainGrid.style.display = 'none';
                updateCartUI();
                updateSaldoDisplay();
                window.scrollTo({ top: 0, behavior: 'smooth' });
            }

            function hideCartPage() {
                cartPage.classList.remove('active');
                mainGrid.style.display = 'grid';
            }

            cartIcon.addEventListener('click', function() {
                cartPage.classList.contains('active') ? hideCartPage() : showCartPage();
            });
            closeCartBtn.addEventListener('click', hideCartPage);

            // ===== TOGGLE WISHLIST =====
            function showWishlistPage() {
                wishlistPage.classList.add('active');
                cartPage.classList.remove('active');
                mainGrid.style.display = 'none';
                renderWishlist();
                window.scrollTo({ top: 0, behavior: 'smooth' });
            }

            function hideWishlistPage() {
                wishlistPage.classList.remove('active');
                mainGrid.style.display = 'grid';
            }

            wishlistNavBtn.addEventListener('click', function(e) {
                e.preventDefault();
                showWishlistPage();
            });
            closeWishlistBtn.addEventListener('click', hideWishlistPage);

            // ===== LOGIN / REGISTER =====
            function showLogin() {
                loginOverlay.classList.add('active');
                document.querySelector('[data-tab="login"]').click();
            }

            function hideLogin() {
                loginOverlay.classList.remove('active');
            }

            loginNavBtn.addEventListener('click', function(e) {
                e.preventDefault();
                showLogin();
            });

            registerNavBtn.addEventListener('click', function(e) {
                e.preventDefault();
                showLogin();
                document.querySelector('[data-tab="register"]').click();
            });

            closeLoginBtn.addEventListener('click', hideLogin);
            loginOverlay.addEventListener('click', function(e) {
                if (e.target === this) hideLogin();
            });

            // Tab切换
            document.querySelectorAll('.tab-buttons button').forEach(btn => {
                btn.addEventListener('click', function() {
                    document.querySelectorAll('.tab-buttons button').forEach(b => b.classList.remove('active'));
                    this.classList.add('active');
                    const tab = this.dataset.tab;
                    document.querySelectorAll('.form-group').forEach(f => f.classList.remove('active'));
                    if (tab === 'login') document.getElementById('loginForm').classList.add('active');
                    else document.getElementById('registerForm').classList.add('active');
                });
            });

            loginBtn.addEventListener('click', function() {
                const username = loginUsername.value.trim();
                const password = loginPassword.value.trim();
                if (username && password) {
                    isLoggedIn = true;
                    currentUser = username;
                    hideLogin();
                    showToast(`✅ Selamat datang, ${username}!`);
                    const loginNav = document.getElementById('loginNavBtn');
                    loginNav.innerHTML = `<i class="fas fa-user-check"></i> ${username}`;
                    loginNav.style.color = '#60a5fa';
                    updateCheckoutButton();
                } else {
                    showToast('⚠️ Isi username dan password!');
                }
            });

            registerBtn.addEventListener('click', function() {
                const username = regUsername.value.trim();
                const email = regEmail.value.trim();
                const password = regPassword.value.trim();
                const confirm = regConfirm.value.trim();
                if (!username || !email || !password || !confirm) {
                    showToast('⚠️ Semua field harus diisi!');
                    return;
                }
                if (password !== confirm) {
                    showToast('⚠️ Password dan konfirmasi tidak cocok!');
                    return;
                }
                if (password.length < 4) {
                    showToast('⚠️ Password minimal 4 karakter!');
                    return;
                }
                // Simulasi registrasi
                isLoggedIn = true;
                currentUser = username;
                saldo = 150000; // Bonus saldo untuk user baru
                hideLogin();
                showToast(`🎉 Registrasi berhasil! Selamat datang ${username}! Bonus saldo Rp 150.000`);
                const loginNav = document.getElementById('loginNavBtn');
                loginNav.innerHTML = `<i class="fas fa-user-check"></i> ${username}`;
                loginNav.style.color = '#60a5fa';
                updateSaldoDisplay();
                updateCheckoutButton();
            });

            // ===== TOPUP SALDO =====
            topupBtn.addEventListener('click', function() {
                const amount = parseInt(topupInput.value);
                if (!amount || amount < 10000) {
                    showToast('⚠️ Minimal topup Rp 10.000');
                    return;
                }
                saldo += amount;
                updateSaldoDisplay();
                showToast(`💰 Topup berhasil! Saldo +Rp ${amount.toLocaleString('id-ID')}`);
                topupInput.value = '';
                updateCheckoutButton();
            });

            // ===== CHECKOUT =====
            checkoutBtn.addEventListener('click', function() {
                const { total, items } = getCartTotal();
                if (items === 0) {
                    showToast('⚠️ Keranjang kosong!');
                    return;
                }
                if (!isLoggedIn) {
                    showLogin();
                    showToast('⚠️ Silakan login terlebih dahulu!');
                    return;
                }

                const paymentMethod = document.querySelector('input[name="payment"]:checked');
                const method = paymentMethod ? paymentMethod.value : 'Saldo';

                if (method === 'Saldo') {
                    if (saldo < total) {
                        showToast(`⚠️ Saldo tidak cukup! Butuh Rp ${(total - saldo).toLocaleString('id-ID')}`);
                        return;
                    }
                    saldo -= total;
                    updateSaldoDisplay();
                    showToast(`💳 Pembayaran via Saldo berhasil! Sisa saldo: Rp ${saldo.toLocaleString('id-ID')}`);
                } else {
                    showToast(`💳 Pembayaran via ${method} berhasil! Total: Rp ${total.toLocaleString('id-ID')}`);
                }

                cart = [];
                updateCartUI();
                setTimeout(hideCartPage, 1500);
            });

            // ===== TESTIMONI =====
            function renderTestimonials() {
                testimoniList.innerHTML = '';
                testimonials.forEach(t => {
                    const div = document.createElement('div');
                    div.className = 'testimoni-item';
                    const stars = '⭐'.repeat(t.rating) + '☆'.repeat(5 - t.rating);
                    div.innerHTML = `
                        <div>
                            <span class="user"><i class="fas fa-user-circle"></i> ${t.nama}</span>
                            <span class="rating">${stars}</span>
                            <span class="date">${t.date}</span>
                        </div>
                        <div class="comment">"${t.komentar}"</div>
                        <div class="product-ref">📱 ${t.produk}</div>
                    `;
                    testimoniList.appendChild(div);
                });
            }

            submitTestimoniBtn.addEventListener('click', function() {
                const nama = testimoniNama.value.trim();
                const produk = testimoniProduk.value;
                const komentar = testimoniKomentar.value.trim();
                const rating = parseInt(testimoniRating.value);

                if (!nama || !komentar) {
                    showToast('⚠️ Nama dan komentar harus diisi!');
                    return;
                }

                const today = new Date();
                const dateStr = today.toISOString().split('T')[0];

                testimonials.unshift({
                    nama: nama,
                    produk: produk,
                    komentar: komentar,
                    rating: rating,
                    date: dateStr
                });

                renderTestimonials();
                showToast('✅ Testimoni berhasil dikirim!');
                testimoniKomentar.value = '';
            });

            // ===== LIVE CHAT =====
            function toggleChat() {
                if (isChatOpen) {
                    chatOverlay.classList.remove('active');
                    isChatOpen = false;
                    chatBadge.textContent = chatCount > 0 ? chatCount : '';
                    if (chatCount > 0) chatBadge.style.display = 'flex';
                    else chatBadge.style.display = 'none';
                } else {
                    chatOverlay.classList.add('active');
                    isChatOpen = true;
                    chatCount = 0;
                    chatBadge.style.display = 'none';
                }
            }

            chatBubble.addEventListener('click', toggleChat);
            closeChatBtn.addEventListener('click', toggleChat);

            fullSupportBtn.addEventListener('click', function() {
                if (!isChatOpen) toggleChat();
            });

            function sendChatMessage() {
                const msg = chatInput.value.trim();
                if (!msg) return;

                const now = new Date();
                const timeStr = now.getHours().toString().padStart(2, '0') + ':' + now.getMinutes().toString().padStart(2,
                '0');

                const div = document.createElement('div');
                div.className = 'chat-msg user';
                div.innerHTML = `<p>${msg}</p><span class="time">${timeStr}</span>`;
                chatMessages.appendChild(div);

                chatInput.value = '';
                chatMessages.scrollTop = chatMessages.scrollHeight;

                // Balasan otomatis dari admin
                setTimeout(() => {
                    const adminReplies = [
                        'Baik, akan kami proses. 😊',
                        'Terima kasih atas informasinya!',
                        'Ada yang bisa kami bantu lagi?',
                        'Baik, siap membantu Anda!',
                        'Produk tersedia, silakan cek keranjang belanja.',
                        'Untuk pengiriman, estimasi 2-3 hari kerja.'
                    ];
                    const reply = adminReplies[Math.floor(Math.random() * adminReplies.length)];
                    const now2 = new Date();
                    const timeStr2 = now2.getHours().toString().padStart(2, '0') + ':' + now2.getMinutes().toString()
                        .padStart(2, '0');
                    const divAdmin = document.createElement('div');
                    divAdmin.className = 'chat-msg admin';
                    divAdmin.innerHTML =
                        `<span class="sender">👤 Admin</span><p>${reply}</p><span class="time">${timeStr2}</span>`;
                    chatMessages.appendChild(divAdmin);
                    chatMessages.scrollTop = chatMessages.scrollHeight;
                }, 1000 + Math.random() * 1500);
            }

            sendChatBtn.addEventListener('click', sendChatMessage);
            chatInput.addEventListener('keypress', function(e) {
                if (e.key === 'Enter') sendChatMessage();
            });

            // ===== TOAST =====
            function showToast(msg) {
                toastText.textContent = msg;
                toast.style.display = 'block';
                toast.style.opacity = '1';
                clearTimeout(window.toastTimer);
                window.toastTimer = setTimeout(() => {
                    toast.style.opacity = '0';
                    setTimeout(() => { toast.style.display = 'none'; }, 300);
                }, 3000);
            }

            // ===== SEARCH =====
            const searchInput = document.querySelector('.search-box input');
            searchInput.addEventListener('input', function() {
                const keyword = this.value.toLowerCase().trim();
                const cards = document.querySelectorAll('.product-card');
                cards.forEach((card, index) => {
                    const name = products[index]?.name.toLowerCase() || '';
                    const brand = products[index]?.brand.toLowerCase() || '';
                    card.style.display = (name.includes(keyword) || brand.includes(keyword) || keyword === '') ?
                        'flex' : 'none';
                });
            });

            // ===== INIT =====
            renderProducts();
            renderTestimonials();
            renderWishlist();
            cartBadge.textContent = '0';
            updateCartUI();
            updateSaldoDisplay();
            checkoutBtn.disabled = true;
            chatBadge.textContent = '1';
            console.log('BuyGadget by Sabrina siap!');
        })();
    </script>
</body>
</html>
