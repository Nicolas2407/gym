<script setup>
import { ref } from "vue";

const leftDrawerOpen = ref(false);

const toggleLeftDrawer = () => {
  leftDrawerOpen.value = !leftDrawerOpen.value;
};
</script>
<template>
  <q-layout view="lHh Lpr lFf">

    <q-header elevated class="bg-red-8">
      <q-toolbar>

        <q-toolbar-title class="text-center">
          💪 Gym Rat APP
        </q-toolbar-title>

      </q-toolbar>
    </q-header>

    <q-page-container>
      <router-view />
    </q-page-container>

  </q-layout>
</template>

<script setup>
</script>