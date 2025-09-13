<script lang="ts" setup>
import StackArea from "./StackArea.vue";
import {useOpActionStore} from "./stores/op_action.ts";

const op_action_store = useOpActionStore();

</script>

<template>
  <div id="menubar">
    <button class="menubar-btn" @click="op_action_store.save_stack">Save</button>
  </div>
  <div id="content">
    <div id="l_bar"></div>
    <StackArea></StackArea>
    <div id="r_bar"></div>
  </div>
</template>

<style scoped>

#menubar {
  display: flex;
  position: fixed;
  /* TODO: Stupid Solution */
  width: calc(100% - 0.5em);
  z-index: 1000;

  background-color: #ffa66d;

  border-style: solid;
  border-color: #242424;
  border-width: 0.25em;
  border-bottom-left-radius: 1.5em;
  border-bottom-right-radius: 1.5em;

  min-height: 5em;
}

#l_bar, #r_bar {
  flex: 1;
  background-color: #ffe296;

  border-color: #242424;
  border-width: 0.25em;
}

#l_bar {
  border-right-style: solid;
}

#r_bar {
  border-left-style: solid;
}

.menubar-btn {
  justify-self: left;
  padding: 0.5em;
  background-color: transparent;
  cursor: pointer;

  font-size: 1.5em;
  font-family: JetBrains Mono, serif;
  color: #242424;
}

#content {
  display: flex;
  justify-content: center;
}

</style>
