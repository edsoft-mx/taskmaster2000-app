<script setup>
// Epics only exist at level 0: this container is rendered by the board for root epics only.
// Its children are rendered with the (recursive) TMTaskContainer.
import TMKanban from 'components/tmKanban.vue'
import { ref, inject } from 'vue'
import TMTaskContainer from 'components/tmTaskContainer.vue'
import TMMarkdown from 'components/tmMarkdown.vue'

defineOptions({
  name: 'TMEpicContainer',
})

const props = defineProps({
  states: {
    type: Array,
    required: true,
  },
  epic: {
    type: Object,
    required: true,
  },
  idBoard: {
    type: [String, Number],
    required: true,
  },
})

const globalSelectedTask = inject('globalSelectedTask')
// board-level handlers (select, toggleEpic, goToEpicParent, ...), provided by board.vue
const boardActions = inject('boardActions', {})

let showDetails = ref(false)

function act(name, item) {
  boardActions[name]?.(item)
}

function toggleSuperTaskInfo() {
  showDetails.value = !showDetails.value
}

function editTask() {
  const params = new URLSearchParams({
    idBoard: props.epic.idBoard,
    hierarchy: props.epic.hierarchy,
  })
  window.electronAPI.openTaskPage('newTask', `${params}`)
}

function epicDetail() {
  let result = ''
  if (props.epic.description) {
    result += `## Description:\n${props.epic.description}\n`
  }
  return result
}

function getClasses() {
  let result = 'superTask'
  if (globalSelectedTask.value != null && globalSelectedTask.value?.idTask === props.epic.idTask) {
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
    :style="`border: solid 4px ${epic.color}`"
    :id="`epic-container-${epic.idTask}`"
  >
    <img src="epic.png" style="width: 16px; height: 16px; vertical-align: middle" />&nbsp;
    <button
      @click="act('goToEpicParent', epic)"
      title="Go to Parent Task"
      class="buttonTaskAction2"
    >
      <span class="material-icons-outlined material-icons">zoom_out</span>
    </button>
    <button
      @click="act('toggleEpic', epic)"
      :title="epic.expanded ? 'Hide Tasks' : 'Show Tasks'"
      class="buttonTaskAction2"
    >
      <span class="material-icons-outlined material-icons" v-if="!epic.expanded">expand_more</span>
      <span class="material-icons-outlined material-icons" v-if="epic.expanded">expand_less</span>
    </button>
    &nbsp;
    <b>{{ epic.key }}</b> - {{ epic.title }} <span class="state">{{ epic.state }}</span>
    &nbsp;
    <button
      @click="act('select', epic); toggleSuperTaskInfo()"
      title="Show description"
      class="buttonTaskAction2"
      style="position: relative"
    >
      <span class="material-icons-outlined material-icons">info</span>
    </button>
    <button
      @click="editTask"
      type="button"
      title="Edit task"
      class="buttonTaskAction2"
      style="position: relative"
    >
      <span class="material-icons-outlined material-icons">edit</span>
    </button>
    <div v-if="showDetails" class="summary">
      <TMMarkdown :markdown="epicDetail()" />
    </div>

    <TMKanban
      :parent="epic"
      :tasks="epic.subTasks"
      :states="states"
      :id-board="idBoard"
      :idPrefix="`epic_${epic.idTask}`"
    />
    <template v-for="task in epic.subTasks" :key="task.idTask">
      <div v-if="isExpandable(task)" style="margin-left: 32px">
        <TMTaskContainer :states="states" :task="task" :id-board="idBoard" />
      </div>
    </template>
  </div>
</template>

<style scoped></style>
