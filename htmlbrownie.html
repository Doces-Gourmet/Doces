<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Brownie Gourmet - Pedidos Online</title>
    <style>
        :root {
            --primary: #4a2c1d;
            --accent: #d97724;
            --bg: #faf7f2;
            --card-bg: #ffffff;
            --text: #332219;
            --gray: #8c7b70;
            --light-gray: #eee2d8;
            --success: #2e7d32;
        }

        * { 
            box-sizing: border-box; 
            margin: 0; 
            padding: 0; 
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; 
        }

        body { 
            background-color: var(--bg); 
            color: var(--text); 
            padding-bottom: 80px; 
        }

        header {
            background-color: var(--primary); 
            color: white; 
            padding: 20px 15px; 
            text-align: center;
            border-bottom: 4px solid var(--accent); 
            position: relative;
        }

        header h1 { 
            font-size: 1.8rem; 
            margin-bottom: 5px; 
        }

        header p { 
            color: #f3d2b8; 
            font-size: 0.95rem; 
            font-style: italic; 
        }

        .btn-admin {
            position: absolute; 
            right: 15px; 
            top: 20px; 
            background-color: var(--accent);
            color: white; 
            border: none; 
            padding: 8px 14px; 
            border-radius: 6px; 
            cursor: pointer; 
            font-weight: bold;
        }

        .banner-promo { 
            background-color: var(--accent); 
            color: white; 
            text-align: center; 
            padding: 10px; 
            font-weight: bold; 
            font-size: 0.95rem; 
        }

        .container { 
            max-width: 1000px; 
            margin: 20px auto; 
            padding: 0 15px; 
            display: grid; 
            grid-template-columns: 1fr; 
            gap: 25px; 
        }

        @media(min-width: 768px) { 
            .container { 
                grid-template-columns: 2fr 1.2fr; 
            } 
        }

        .section-title { 
            font-size: 1.3rem; 
            color: var(--primary); 
            margin-bottom: 15px; 
            border-bottom: 2px solid var(--accent); 
            padding-bottom: 5px; 
        }

        /* CARDÁPIO & IMAGENS */
        .products-grid { 
            display: grid; 
            grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); 
            gap: 15px; 
        }

        .product-card { 
            background-color: var(--card-bg); 
            border: 1px solid var(--light-gray); 
            border-radius: 10px; 
            padding: 15px; 
            display: flex; 
            flex-direction: column; 
            justify-content: space-between; 
            box-shadow: 0 2px 5px rgba(0,0,0,0.05); 
            transition: transform 0.2s, box-shadow 0.2s;
        }

        .product-card:hover {
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }

        .product-img {
            width: 100%;
            height: 140px;
            object-fit: cover;
            border-radius: 8px;
            margin-bottom: 10px;
            background-color: #eee2d8;
        }

        .product-card h3 { 
            font-size: 1.1rem; 
            color: var(--primary); 
            margin-bottom: 6px; 
        }

        .product-card p { 
            font-size: 0.85rem; 
            color: var(--gray); 
            margin-bottom: 12px; 
            flex-grow: 1; 
            line-height: 1.3;
        }

        .combo-selects {
            margin-bottom: 10px;
            display: flex;
            flex-direction: column;
            gap: 6px;
        }

        .combo-selects label {
            font-size: 0.75rem;
            font-weight: bold;
            color: var(--primary);
        }

        .combo-selects select {
            width: 100%;
            padding: 6px;
            border: 1px solid var(--light-gray);
            border-radius: 6px;
            font-size: 0.8rem;
            background: #fff;
        }

        .product-bottom { 
            display: flex; 
            justify-content: space-between; 
            align-items: center; 
            margin-top: 10px; 
        }

        .product-price { 
            font-size: 1.1rem; 
            font-weight: bold; 
            color: var(--accent); 
        }

        .btn-add { 
            background-color: var(--accent); 
            color: white; 
            border: none; 
            padding: 8px 14px; 
            border-radius: 6px; 
            cursor: pointer; 
            font-weight: bold; 
            transition: background 0.2s;
        }

        .btn-add:hover {
            background-color: #b86018;
        }

        /* CARRINHO */
        .cart-box { 
            background-color: var(--card-bg); 
            border: 1px solid var(--light-gray); 
            border-radius: 10px; 
            padding: 20px; 
            box-shadow: 0 2px 8px rgba(0,0,0,0.08); 
            position: sticky; 
            top: 20px; 
        }

        .cart-items { 
            max-height: 200px; 
            overflow-y: auto; 
            margin-bottom: 15px; 
            border-bottom: 1px solid var(--light-gray); 
            padding-bottom: 10px; 
        }

        .cart-item { 
            display: flex; 
            justify-content: space-between; 
            align-items: center; 
            margin-bottom: 10px; 
            font-size: 0.9rem; 
        }

        .qty-controls { 
            display: flex; 
            align-items: center; 
            gap: 6px; 
        }

        .btn-qty { 
            background-color: var(--light-gray); 
            border: none; 
            width: 24px; 
            height: 24px; 
            border-radius: 4px; 
            cursor: pointer; 
            font-weight: bold; 
        }

        .form-group { margin-bottom: 15px; }
        .form-group label { display: block; font-size: 0.85rem; font-weight: bold; color: var(--primary); margin-bottom: 5px; }
        .form-group input, .form-group select { width: 100%; padding: 10px; border: 1px solid var(--light-gray); border-radius: 6px; font-size: 0.9rem; }

        .summary-row { display: flex; justify-content: space-between; font-size: 0.95rem; margin-bottom: 6px; }
        .summary-total { font-size: 1.2rem; font-weight: bold; color: var(--primary); border-top: 1px solid var(--light-gray); padding-top: 10px; margin-top: 10px; }

        .btn-submit { 
            width: 100%; 
            background-color: var(--success); 
            color: white; 
            border: none; 
            padding: 14px; 
            border-radius: 8px; 
            font-size: 1rem; 
            font-weight: bold; 
            cursor: pointer; 
            margin-top: 15px; 
            transition: opacity 0.2s;
        }

        /* PAINEL DE PEDIDOS (ADMIN) */
        .admin-panel { 
            display: none; 
            background: white; 
            padding: 20px; 
            border-radius: 12px; 
            margin: 20px auto; 
            max-width: 1000px; 
            box-shadow: 0 4px 12px rgba(0,0,0,0.1); 
        }

        .order-card-admin { 
            border: 1px solid var(--light-gray); 
            border-left: 6px solid var(--accent); 
            padding: 15px; 
            margin-bottom: 15px; 
            border-radius: 8px; 
        }

        .order-status { 
            font-weight: bold; 
            padding: 4px 8px; 
            border-radius: 4px; 
            display: inline-block; 
            font-size: 0.8rem; 
            margin-top: 5px; 
        }

        .status-pendente { background: #ffe0b2; color: #e65100; }
        .status-separacao { background: #bbdefb; color: #0d47a1; }
        .status-concluido { background: #c8e6c9; color: #1b5e20; }

        .btn-status { 
            margin-right: 5px; 
            margin-top: 10px; 
            padding: 6px 12px; 
            border: none; 
            border-radius: 4px; 
            cursor: pointer; 
            font-size: 0.8rem; 
            font-weight: bold; 
        }
    </style>
</head>
<body>

    <header>
        <h1>🍫 Brownie Gourmet</h1>
        <p>"Um pedaço de felicidade no seu dia."</p>
        <button class="btn-admin" onclick="toggleAdmin()">📋 Painel da Loja</button>
    </header>

    <div class="banner-promo">⚡ PROMOÇÃO: Combo Duplo por apenas R$ 34,00!</div>

    <div id="adminPanel" class="admin-panel">
        <h2 class="section-title">📦 Painel de Controle - Pedidos Recebidos</h2>
        <div id="adminOrdersList">
            <p style="color: var(--gray);">Nenhum pedido recebido ainda nesta sessão.</p>
        </div>
    </div>

    <div class="container" id="clientView">
        <div>
            <h2 class="section-title">Nossos Brownies</h2>
            <div class="products-grid">
                
                <div class="product-card">
                    <img src="https://images.unsplash.com/photo-1606313564200-e75d5e30476c?auto=format&fit=crop&w=600&q=80" 
                         onerror="this.src='https://images.unsplash.com/photo-1564355808539-22fda35bed7e?auto=format&fit=crop&w=600&q=80'" 
                         alt="Brownie Tradicional" class="product-img">
                    <div>
                        <h3>Brownie Tradicional</h3>
                        <p>Massa molhadinha com puro chocolate meio amargo e casquinha crocante.</p>
                    </div>
                    <div class="product-bottom">
                        <span class="product-price">R$ 18,00</span>
                        <button class="btn-add" onclick="addToCart('Brownie Tradicional', 18)">Adicionar</button>
                    </div>
                </div>

                <div class="product-card">
                    <img src="https://images.unsplash.com/photo-1515037893149-de7f840978e2?auto=format&fit=crop&w=600&q=80" 
                         onerror="this.src='https://images.unsplash.com/photo-1564355808539-22fda35bed7e?auto=format&fit=crop&w=600&q=80'" 
                         alt="Brownie com Nozes" class="product-img">
                    <div>
                        <h3>Brownie com Nozes</h3>
                        <p>Receita artesanal enriquecida com nozes crocantes selecionadas.</p>
                    </div>
                    <div class="product-bottom">
                        <span class="product-price">R$ 18,00</span>
                        <button class="btn-add" onclick="addToCart('Brownie com Nozes', 18)">Adicionar</button>
                    </div>
                </div>

                <div class="product-card">
                    <img src="https://images.unsplash.com/photo-1589293119873-1081e741a690?auto=format&fit=crop&w=600&q=80" 
                         onerror="this.src='https://images.unsplash.com/photo-1606313564200-e75d5e30476c?auto=format&fit=crop&w=600&q=80'" 
                         alt="Brownie com Nutella" class="product-img">
                    <div>
                        <h3>Brownie com Nutella</h3>
                        <p>Com generosa camada e recheio de Nutella® original.</p>
                    </div>
                    <div class="product-bottom">
                        <span class="product-price">R$ 18,00</span>
                        <button class="btn-add" onclick="addToCart('Brownie com Nutella', 18)">Adicionar</button>
                    </div>
                </div>

                <div class="product-card">
                    <img src="https://images.unsplash.com/photo-1624353365286-3f8d62daad51?auto=format&fit=crop&w=600&q=80" 
                         onerror="this.src='https://images.unsplash.com/photo-1564355808539-22fda35bed7e?auto=format&fit=crop&w=600&q=80'" 
                         alt="Caramelo Salgado" class="product-img">
                    <div>
                        <h3>Caramelo Salgado</h3>
                        <p>Combinação do doce do caramelo artesanal com toque de flor de sal.</p>
                    </div>
                    <div class="product-bottom">
                        <span class="product-price">R$ 18,00</span>
                        <button class="btn-add" onclick="addToCart('Caramelo Salgado', 18)">Adicionar</button>
                    </div>
                </div>

                <div class="product-card" style="border: 2px solid var(--accent);">
                    <img src="https://images.unsplash.com/photo-1564355808539-22fda35bed7e?auto=format&fit=crop&w=600&q=80" 
                         onerror="this.src='https://images.unsplash.com/photo-1606313564200-e75d5e30476c?auto=format&fit=crop&w=600&q=80'" 
                         alt="Combo Duplo" class="product-img">
                    <div>
                        <h3>🔥 Combo Duplo</h3>
                        <p>Escolha 2 brownies abaixo para garantir seu desconto de R$ 2,00!</p>
                        
                        <div class="combo-selects">
                            <div>
                                <label for="flavor1">1º Sabor:</label>
                                <select id="flavor1">
                                    <option value="Brownie Tradicional">Brownie Tradicional</option>
                                    <option value="Brownie com Nozes">Brownie com Nozes</option>
                                    <option value="Brownie com Nutella">Brownie com Nutella</option>
                                    <option value="Caramelo Salgado">Caramelo Salgado</option>
                                </select>
                            </div>
                            <div>
                                <label for="flavor2">2º Sabor:</label>
                                <select id="flavor2">
                                    <option value="Brownie Tradicional">Brownie Tradicional</option>
                                    <option value="Brownie com Nozes" selected>Brownie com Nozes</option>
                                    <option value="Brownie com Nutella">Brownie com Nutella</option>
                                    <option value="Caramelo Salgado">Caramelo Salgado</option>
                                </select>
                            </div>
                        </div>
                    </div>
                    <div class="product-bottom">
                        <span class="product-price">R$ 34,00</span>
                        <button class="btn-add" onclick="addComboToCart()">Adicionar</button>
                    </div>
                </div>

            </div>
        </div>

        <div>
            <div class="cart-box">
                <h2 class="section-title">Seu Pedido</h2>
                <div id="cartItems" class="cart-items">
                    <p style="text-align:center; color:var(--gray);">Carrinho vazio.</p>
                </div>

                <form id="orderForm" onsubmit="handleOrderSubmit(event)">
                    <div class="form-group">
                        <label>Seu Nome *</label>
                        <input type="text" id="clientName" placeholder="Ex: João Silva" required>
                    </div>

                    <div class="form-group">
                        <label>Telefone / WhatsApp *</label>
                        <input type="tel" id="clientPhone" placeholder="(00) 00000-0000" required>
                    </div>

                    <div class="form-group">
                        <label>Opção de Entrega / Retirada *</label>
                        <select id="deliveryOption" onchange="calculateTotals()" required>
                            <option value="PDV 1 (Corredor Bloco B)">Retirada - PDV 1 (Corredor Bloco B)</option>
                            <option value="PDV 2 (Pátio de Convivência)">Retirada - PDV 2 (Pátio Externo)</option>
                            <option value="Delivery">Delivery / Entrega (Taxa R$ 5,00)</option>
                        </select>
                    </div>

                    <div class="form-group">
                        <label>Forma de Pagamento *</label>
                        <select id="paymentMethod" required>
                            <option value="Pix">Pix (QR Code)</option>
                            <option value="Cartão de Crédito">Cartão de Crédito</option>
                            <option value="Cartão de Débito">Cartão de Débito</option>
                            <option value="Dinheiro">Dinheiro</option>
                        </select>
                    </div>

                    <div class="summary-row"><span>Subtotal:</span><span id="subtotalVal">R$ 0,00</span></div>
                    <div class="summary-row"><span>Taxa Entrega:</span><span id="deliveryFeeVal">R$ 0,00</span></div>
                    <div class="summary-row summary-total"><span>Total:</span><span id="totalVal">R$ 0,00</span></div>

                    <button type="submit" class="btn-submit" id="btnSubmit" disabled style="opacity: 0.5;">📱 Enviar Pedido via WhatsApp</button>
                </form>
            </div>
        </div>
    </div>

    <script>
        // NÚMERO DO WHATSAPP DA LOJA (Com DDD)
        const SEU_WHATSAPP = "5562982317500"; 

        let cart = [];
        let orders = JSON.parse(localStorage.getItem('brownie_orders') || '[]');

        function addToCart(title, price) {
            const index = cart.findIndex(i => i.title === title);
            if (index > -1) cart[index].qty++;
            else cart.push({ title, price, qty: 1 });
            updateCartUI();
        }

        function addComboToCart() {
            const f1 = document.getElementById('flavor1').value;
            const f2 = document.getElementById('flavor2').value;
            const comboTitle = `Combo Duplo (${f1} + ${f2})`;
            
            addToCart(comboTitle, 34);
        }

        function changeQty(index, delta) {
            cart[index].qty += delta;
            if (cart[index].qty <= 0) cart.splice(index, 1);
            updateCartUI();
        }

        function updateCartUI() {
            const container = document.getElementById('cartItems');
            const btn = document.getElementById('btnSubmit');

            if (cart.length === 0) {
                container.innerHTML = '<p style="text-align:center; color:var(--gray);">Carrinho vazio.</p>';
                btn.disabled = true;
                btn.style.opacity = "0.5";
            } else {
                let html = '';
                cart.forEach((item, i) => {
                    html += `<div class="cart-item">
                        <div><b>${item.title}</b><br><small>R$ ${item.price.toFixed(2)}</small></div>
                        <div class="qty-controls">
                            <button type="button" class="btn-qty" onclick="changeQty(${i}, -1)">-</button>
                            <span>${item.qty}</span>
                            <button type="button" class="btn-qty" onclick="changeQty(${i}, 1)">+</button>
                        </div>
                    </div>`;
                });
                container.innerHTML = html;
                btn.disabled = false;
                btn.style.opacity = "1";
            }
            calculateTotals();
        }

        function calculateTotals() {
            const opt = document.getElementById('deliveryOption').value;
            const fee = opt.includes('Delivery') ? 5 : 0;
            const subtotal = cart.reduce((a, b) => a + (b.price * b.qty), 0);
            const total = subtotal + fee;

            document.getElementById('subtotalVal').innerText = `R$ ${subtotal.toFixed(2)}`;
            document.getElementById('deliveryFeeVal').innerText = `R$ ${fee.toFixed(2)}`;
            document.getElementById('totalVal').innerText = `R$ ${total.toFixed(2)}`;
            return { subtotal, fee, total };
        }

        function handleOrderSubmit(e) {
            e.preventDefault();
            const name = document.getElementById('clientName').value;
            const phone = document.getElementById('clientPhone').value;
            const delivery = document.getElementById('deliveryOption').value;
            const payment = document.getElementById('paymentMethod').value;
            const { total } = calculateTotals();

            const orderObj = {
                id: Date.now(),
                client: name,
                phone: phone,
                delivery: delivery,
                payment: payment,
                items: [...cart],
                total: total,
                status: 'Pendente'
            };

            orders.unshift(orderObj);
            localStorage.setItem('brownie_orders', JSON.stringify(orders));

            let msg = `*🍫 NOVO PEDIDO - BROWNIE GOURMET*\n\n`;
            msg += `👤 *Cliente:* ${name}\n`;
            msg += `📞 *WhatsApp:* ${phone}\n`;
            msg += `📍 *Entrega/Retirada:* ${delivery}\n`;
            msg += `💳 *Pagamento:* ${payment}\n\n`;
            msg += `🛒 *Itens:*\n`;
            cart.forEach(i => msg += `• ${i.qty}x ${i.title} (R$ ${(i.price * i.qty).toFixed(2)})\n`);
            msg += `\n💰 *TOTAL:* R$ ${total.toFixed(2)}`;

            const url = `https://wa.me/${SEU_WHATSAPP}?text=${encodeURIComponent(msg)}`;
            window.open(url, '_blank');

            cart = [];
            document.getElementById('orderForm').reset();
            updateCartUI();
            renderAdminOrders();
            alert("Pedido enviado! Você foi redirecionado para o WhatsApp.");
        }

        function toggleAdmin() {
            const panel = document.getElementById('adminPanel');
            panel.style.display = panel.style.display === 'block' ? 'none' : 'block';
            renderAdminOrders();
        }

        function renderAdminOrders() {
            const container = document.getElementById('adminOrdersList');
            if (orders.length === 0) {
                container.innerHTML = '<p style="color: var(--gray);">Nenhum pedido recebido ainda.</p>';
                return;
            }

            let html = '';
            orders.forEach(o => {
                let statusClass = 'status-pendente';
                if (o.status === 'Em Separação') statusClass = 'status-separacao';
                if (o.status === 'Concluído') statusClass = 'status-concluido';

                html += `<div class="order-card-admin">
                    <div style="display:flex; justify-content:space-between; align-items:center;">
                        <b>#${o.id.toString().slice(-4)} - ${o.client} (${o.phone})</b>
                        <span class="order-status ${statusClass}">${o.status}</span>
                    </div>
                    <p style="font-size:0.85rem; margin:6px 0;">📍 ${o.delivery} | 💳 ${o.payment}</p>
                    <div style="font-size:0.85rem; background:#faf7f2; padding:8px; border-radius:4px; margin:6px 0;">
                        ${o.items.map(i => `${i.qty}x ${i.title}`).join(', ')}
                    </div>
                    <p style="margin-top:5px;"><b>Total: R$ ${o.total.toFixed(2)}</b></p>
                    <div>
                        <button class="btn-status" style="background:#bbdefb; color:#0d47a1;" onclick="updateStatus(${o.id}, 'Em Separação')">📦 Em Separação</button>
                        <button class="btn-status" style="background:#c8e6c9; color:#1b5e20;" onclick="updateStatus(${o.id}, 'Concluído')">✅ Concluir Pedido</button>
                    </div>
                </div>`;
            });
            container.innerHTML = html;
        }

        function updateStatus(id, newStatus) {
            const idx = orders.findIndex(o => o.id === id);
            if (idx > -1) {
                orders[idx].status = newStatus;
                localStorage.setItem('brownie_orders', JSON.stringify(orders));
                renderAdminOrders();
            }
        }
    </script>
</body>
</html>