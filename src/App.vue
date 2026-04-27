<template>
  <div>
    <nav>
      <router-link to="/">Home</router-link> |
      <router-link to="/login">Login</router-link> |
      <router-link to="/About">About</router-link>
    </nav>

    <main>
      <router-view></router-view>
    </main>
  </div>
</template>
