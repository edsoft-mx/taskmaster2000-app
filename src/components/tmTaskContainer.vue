<script setup>
import TMKanban from 'components/tmKanban.vue'
// self-import: this component renders itself recursively for expanded sub-tasks (any depth)
import TMTaskContainer from 'components/tmTaskContainer.vue'
import { ref, inject } from 'vue'
import { BoardTask } from 'src/commonObjects.js'
import TMMarkdown from 'components/tmMarkdown.vue'

defineOptions({
  name: 'TMTaskContainer',
})

const props = defineProps({
  states: {
    type: Array,
    required: true,
  },
  task: {
    type: Object,
    required: true,
  },
  idBoard: {
    type: [String, Number],
    required: true,
  },
})

const globalSelectedTask = inject('globalSelectedTask')
// board-level handlers (select, toggleTask, goToParent, ...), provided by board.vue / tabTask.vue
const boardActions = inject('boardActions', {})

let showDetails = ref(false)

function act(name, item) {
  boardActions[name]?.(item)
}

function toggleSuperTaskInfo() {
  showDetails.value = !showDetails.value
}

function editTask() {
  let theTask = new BoardTask(props.task)
  theTask.editTask()
}

function superTaskDetail() {
  let result = ''
  if (props.task.description) {
    result += `## Description:\n${props.task.description}\n`
  }
  if (props.task.notes) {
    result += `## Notes:\n${props.task.notes}\n`
  }
  return result
}

function getClasses() {
  let result = 'superTask'
  if (globalSelectedTask.value != null && globalSelectedTask.value.idTask === props.task.idTask) {
    result += ' selectedTask'
  }
  return result
}

function isExpandable(child) {
  return child.expanded && child.subTasks?.length > 0
}
</script>

<template>
  <div
    :class="getClasses()"
    :style="`border: solid 2px ${task.color}`"
    :id="`super-task-${task.idTask}`"
  >
    <img :src="`${task.taskType}.png`" style="width: 16px; height: 16px; vertical-align: middle" />
    &nbsp;
    <button @click="act('goToParent', task)" title="Go to Parent Task" class="buttonTaskAction2">
      <span class="material-icons-outlined material-icons">zoom_out</span>
    </button>
    <button
      @click="act('toggleTask', task)"
      :title="task.expanded ? 'Hide Subtasks' : 'Show Subtasks'"
      class="buttonTaskAction2"
    >
      <span class="material-icons-outlined material-icons" v-if="!task.expanded">expand_more</span>
      <span class="material-icons-outlined material-icons" v-if="task.expanded">expand_less</span>
    </button>
    &nbsp;
    <b>{{ task.key }}</b> - {{ task.title }} <span class="state">{{ task.state }}</span>
    &nbsp;
    <button
      @click="act('select', task); toggleSuperTaskInfo()"
      title="Show description"
      class="buttonTaskAction2"
    >
      <span class="material-icons-outlined material-icons">info</span>
    </button>
    <button @click="editTask" type="button" title="Edit task" class="buttonTaskAction2">
      <span class="material-icons-outlined material-icons">edit</span>
    </button>
    <div v-if="showDetails" class="summary">
      <TMMarkdown :markdown="superTaskDetail()" />
    </div>

    <TMKanban
      :parent="task"
      :tasks="task.subTasks"
      :states="states"
      :id-board="idBoard"
      :idPrefix="`task_${task.idTask}`"
    />
    <template v-for="child in task.subTasks" :key="child.idTask">
      <div v-if="isExpandable(child)" class="subTaskContainer">
        <TMTaskContainer :states="states" :task="child" :id-board="idBoard" />
      </div>
    </template>
  </div>
</template>

<style scoped>
div.subTaskContainer {
  margin-left: 32px;
}
</style>
