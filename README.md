let cart = [];

function addToCart(name, price) {
  const existingItem = cart.find(item => item.name === name);

  if (existingItem) {
    existingItem.quantity += 1;
  } else {
    cart.push({ name, price, quantity: 1 });
  }

  renderCart();
}

function renderCart() {
  const cartItems = document.getElementById("cart-items");
  const totalEl = document.getElementById("total");

  cartItems.innerHTML = "";

  if (cart.length === 0) {
    cartItems.innerHTML = "<li>Giỏ hàng trống</li>";
    totalEl.textContent = "0";
    return;
  }

  let total = 0;

  cart.forEach(item => {
    const li = document.createElement("li");
    const itemTotal = item.price * item.quantity;
    total += itemTotal;

    li.textContent = `${item.name} x${item.quantity} - ${itemTotal.toLocaleString("vi-VN")} VNĐ`;
    cartItems.appendChild(li);
  });

  totalEl.textContent = total.toLocaleString("vi-VN");
}

function checkout() {
  if (cart.length === 0) {
    alert("Giỏ hàng chưa có sản phẩm.");
    return;
  }

  alert("Đặt hàng thành công!");
  cart = [];
  renderCart();
}

renderCart();
