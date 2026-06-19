<template>
  <div>
    <nav>
      <router-link to="/">Home</router-link> |
      <router-link to="/products">Products</router-link> |
      <router-link to="/wishlist">Wishlist</router-link> |
      <router-link to="/cart">Cart</router-link> |
      <router-link to="/orders">Orders</router-link> |
      <router-link to="/profile">Profile</router-link> |
      <router-link to="/login">Login</router-link>
    </nav>

    <hr />

    <router-view />
  </div>
</template>