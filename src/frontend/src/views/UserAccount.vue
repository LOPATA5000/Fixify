  <template>
    <div id="app">
      <NavBar />
      <div class="page-wrapper">


      </div>
      <AppFooter/>
    </div>
  </template>

  <script>
  import NavBar from '/src/components/NavigationBar.vue';
  import AppFooter from '/src/components/AppFooter.vue';

  export default {
    components: {
      NavBar,
      AppFooter,
    },
  };
  </script>

  <style scoped >


  </style>
