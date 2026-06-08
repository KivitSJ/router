<script setup></script>

<template>
  <nav>
    <ul>
      <li><RouterLink to="/">Overview</RouterLink></li>
      <li><RouterLink to="/create">Create</RouterLink></li>
      <li><RouterLink to="/edit">Edit</RouterLink></li>
    </ul>
  </nav>
  <RouterView />
</template>

<style scoped>
a,
a:hover,
a:visited {
  color: white;
  text-decoration: none;
}

a:active {
  background-color: #45a049;
}
nav {
  background-color: #f8f8f8;
  display: flex;
  justify-content: center;
  padding: 1rem;
  text-align: center;
}
ul {
  display: inline-block;
  list-style: none;
  display: flex;
  gap: 1rem;
  text-align: center;
}

li {
  width: 100px;
  padding: 0.5rem;
  border-radius: 5px;
  background-color: #4caf50;
  color: white;
  font-weight: bold;
}
li:hover {
  background-color: #45a049;
}
</style>
