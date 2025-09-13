<script lang="ts" setup>

import {computed, onMounted, reactive, type Reactive, ref, shallowReactive, useTemplateRef} from "vue";
import {Bodies, Body, Composite, Engine, Events, Runner, Sleeping, Vector as Vec} from 'matter-js';
import axios from "axios";
import {useOpActionStore} from "./stores/op_action.ts"

interface Rect {
  cx: number;
  cy: number;
  width: number;
  aspect_ratio: number;
  angle: number;
}

interface BlockInfo {
  name: string;
  img_path: string;
  start_rect: Rect;
}

class BlockState {
  block_info: Reactive<BlockInfo>;
  body: Reactive<Body>;
  width = computed(() => this.block_info.start_rect.width);
  left = computed(() => this.body.position.x - this.width.value / 2);
  height = computed(() => this.width.value / this.block_info.start_rect.aspect_ratio);
  top = computed(() => this.body.position.y - this.height.value / 2);
  angle = computed(() => this.body.angle);

  constructor(block_info: BlockInfo) {
    this.block_info = reactive(block_info);
    this.body = reactive(
        Bodies.rectangle(
            this.block_info.start_rect.cx,
            this.block_info.start_rect.cy,
            this.width.value,
            this.height.value, {angle: this.block_info.start_rect.angle})
    );

    Composite.add(engine.world, [this.body]);
  }

  lock_info(): BlockInfo {
    this.block_info.start_rect.cx = this.body.position.x;
    this.block_info.start_rect.cy = this.body.position.y;
    this.block_info.start_rect.angle = this.body.angle;

    return this.block_info;
  }
}

const stack_height = ref(100);
const blocks = shallowReactive<BlockState[]>([]);

const stack_area = useTemplateRef("stack_area")!!;
const op_action_store = useOpActionStore();

let block_dragged: BlockState | null = null;
let drag_offset = Vec.create();
let mouse_pos = Vec.create();
let last_drag_timestamp = 0;

function mouse_move(event: MouseEvent) {
  const rect = stack_area.value!!.getBoundingClientRect();
  mouse_pos.x = (event.clientX - rect.left) / rect.width * 100;
  mouse_pos.y = (event.clientY - rect.top) / rect.width * 100;
}

function begin_drag_block(block: BlockState) {
  block_dragged = block;
  drag_offset = Vec.sub(mouse_pos, block.body.position);
}

function end_drag_block() {
  block_dragged = null;
}

onMounted(() => {
  axios
      .get("http://localhost:8000/get/stack")
      .then(response => {
        for (let block of response.data.blocks) {
          blocks.push(new BlockState(block));
        }
        stack_height.value = response.data.stack_height;
      })
})

op_action_store.$onAction(({name, after}) => {
  if (name === "save_stack") {
    after((_) => {
      axios
          .post("http://localhost:8000/set/stack",
          {"blocks": blocks.map(block => block.lock_info()), "stack_height": stack_height.value});
    })
  }
})

const engine = Engine.create();
const runner = Runner.create();

engine.gravity.scale = 0.0002;

let floor = Bodies.rectangle(50, stack_height.value + 5, 100, 10, {isStatic: true});
let left_wall = Bodies.rectangle(-5, stack_height.value / 2, 10, stack_height.value, {isStatic: true});
let right_wall = Bodies.rectangle(105, stack_height.value / 2, 10, stack_height.value, {isStatic: true});

Composite.add(engine.world, [floor, left_wall, right_wall]);

Events.on(engine, "afterUpdate", (_event) => {
  if (block_dragged) {
    Body.setVelocity(block_dragged.body,
        Vec.mult(Vec.sub(mouse_pos, Vec.add(drag_offset, block_dragged.body.position)), 0.2))
    last_drag_timestamp = Date.now();
  }

  for (let body of engine.world.bodies) {
    Sleeping.set(body, !block_dragged && Date.now() - last_drag_timestamp > 500 && Vec.magnitude(body.velocity) < 0.001);
  }
});

document.addEventListener("mouseup", end_drag_block);

Runner.run(runner, engine);
</script>

<template>
  <div id="stack_area" ref="stack_area" @mousemove="mouse_move">
    <div class="block_div" v-for="block in blocks">
      <button :style="{ 'top': `${block.top.value}cqw`,
                      'left': `${block.left.value}cqw`,
                      'rotate': `${block.angle.value}rad`}"
              draggable="true"
              @mousedown="begin_drag_block(block)">

        <img :alt="block.block_info.name"
             :src="block.block_info.img_path"
             :style="{ 'width': `${block.width.value}cqw` }"
             onmousedown="return false">
        <span class="block_text_div" onmousedown="return false" :style="{'background': `url(${block.block_info.img_path})`}">
          Hello
        </span>
      </button>
    </div>
  </div>

</template>

<style scoped>

#stack_area {
  display: block;
  flex-basis: 95em;
  align-self: start;

  container-type: size;

  max-width: 95em;
  aspect-ratio: v-bind("100 / stack_height");

  border-bottom-style: solid;
  border-bottom-width: 0.25em;
  border-bottom-color: #242424;
}

.block_div {
  position: relative;
}

.block_text_div {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);

  font-size: 5em;


  /* &::before {
    content: "Hello";
    position: absolute;
    z-index: -1;
    -webkit-text-stroke: 10px black;
    text-stroke: 10px black;
  } */

  background-clip: text;
  color: transparent;
  filter: invert(1);
}

button {
  display: flex;
  justify-content: center;

  position: absolute;

  padding: 0;

  background-color: transparent;

  border-style: solid;
  border-color: transparent;
  border-radius: 1.5cqw;

  text-align: center;
  overflow: clip;

  cursor: pointer;
}

img {
  flex: 1;
  transition: 0s;
  -webkit-transition: -webkit-filter 0.075s linear;
}

</style>