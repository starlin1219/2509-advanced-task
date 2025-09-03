<script setup>
import { ref, provide, reactive } from 'vue'
import ProductList from './components/ProductList.vue'
import CartView from './components/CartView.vue'
import NotificationView from './components/NotificationView.vue'

const products = ref([
  {
    id: 1,
    name: '耳罩式藍牙耳機',
    description: '舒適配戴，支援降噪技術',
    price: 2490,
    image:
      'https://images.unsplash.com/photo-1546435770-a3e426bf472b?q=80&w=2065&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D',
  },
  {
    id: 4,
    name: '耳罩式彩虹耳機',
    description: '舒適配戴，支援降噪技術',
    price: 1380,
    image:
      'https://images.unsplash.com/photo-1524678606370-a47ad25cb82a?q=80&w=2069&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D',
  },
  {
    id: 5,
    name: '時尚藍牙耳機',
    description: '舒適配戴，支援降噪技術',
    price: 7990,
    image:
      'https://images.unsplash.com/photo-1628116709703-c1c9ad550d36?q=80&w=2071&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D',
  },
  {
    id: 2,
    name: '機械式鍵盤',
    description: '紅軸機械鍵盤，打字手感極佳',
    price: 1890,
    image:
      'https://images.unsplash.com/photo-1595044426077-d36d9236d54a?q=80&w=2070&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D',
  },
  {
    id: 3,
    name: '無線滑鼠',
    description: '靜音按鍵設計，長效電池',
    price: 890,
    image:
      'https://images.unsplash.com/photo-1527814050087-3793815479db?q=80&w=1928&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D',
  },
])

const cart = ref([])

const addCart = (product) => {
  const existProduct = cart.value.find((cItem) => cItem.id === product.id)
  if (existProduct) {
    existProduct.quantity++
  } else {
    cart.value.push({
      ...product,
      quantity: 1,
    })
  }

  showNotification(`「${product.name}」已加入購物車`, 'success')
}

const removeCart = (item) => {
  cart.value = cart.value.filter((c) => c.id !== item.id)

  showNotification(`「${item.name}」已從購物車移除`, 'danger')
}

const notificationState = reactive({
  messages: [], // [{ id, text, type }]
})

const showNotification = (text, type = 'success') => {
  const id = Date.now() + Math.random()
  const msg = { id, text, type }
  notificationState.messages.push(msg)

  setTimeout(() => {
    closeToast(id)
  }, 3000)
}

// 手動關閉 toast
const closeToast = (id) => {
  const index = notificationState.messages.findIndex((msg) => msg.id === id)
  if (index !== -1) {
    notificationState.messages.splice(index, 1)
  }
}

provide('notificationState', notificationState)
provide('closeToast', closeToast)
</script>

<template>
  <div id="app" class="container py-4">
    <div class="row">
      <!-- 商品列表區 -->
      <ProductList :products="products" @add-cart="addCart"></ProductList>

      <!-- 購物車區 -->
      <CartView :cart="cart" @remove-cart="removeCart"></CartView>
    </div>

    <!-- 通知元件 -->
    <NotificationView></NotificationView>
  </div>
</template>
