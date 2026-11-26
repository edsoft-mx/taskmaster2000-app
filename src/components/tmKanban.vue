<script setup>
import TMEpic from 'components/tmEpic.vue'
import TMTask from 'components/tmTask.vue'
import { callApi } from 'src/common'
// import { useUISessionStore } from 'stores/ui_state'
import { computed, inject, ref } from 'vue'

defineOptions({
  name: 'TMKanban',
})

const props = defineProps({
  states: {
    type: Array,
    required: true,
  },
  parent: {
    type: Object,
    required: false,
  },
  tasks: {
    type: Array,
    required: false,
  },
  epics: {
    type: Array,
    required: false,
    default: null,
  },
  expandState: {
    type: String,
    required: false,
    default: '',
  },
  idBoard: {
    type: [String, Number],
    required: true,
  },
  idPrefix: {
    type: String,
    required: false,
  },
})

// const uiStore = useUISessionStore()
let stateDisplayLimit = ref(new Map())
let stateTasksLength = ref(new Map())
let dragInitialState = ''

// board-level handlers (select, maximize, toggleTask, goToDetail, toggleEpic, goToEpicDetail),
// provided by board.vue / tabTask.vue, so nested kanbans don't need to re-emit events up the tree
const boardActions = inject('boardActions', {})

function act(name, item) {
  boardActions[name]?.(item)
}

// let rootElements = computed(()=>{
//   let result = props.epics ? props.epics : []
//   return result.concat(props.tasks)
// })

let epicsIndexed = computed(() => {
  // console.log('Computing epics...')
  let result = new Map()
  let epics = props.epics ? props.epics : []
  let indexTop = new Map()
  for (let epic of epics) {
    //console.log('epic', epic)
    if (!stateDisplayLimit.value.has(epic.state)) {
      stateDisplayLimit.value.set(epic.state, 7)
    }
    let index
    let epics_by_state = []
    if (!result.has(epic.state)) {
      index = 0
      indexTop.set(epic.state, 0)
      result.set(epic.state, epics_by_state)
    } else {
      index = indexTop.get(epic.state)
      epics_by_state = result.get(epic.state)
    }
    epic.displayIndex = index
    index++
    indexTop.set(epic.state, index)
    epics_by_state.push(epic)
  }
  return result
})

let tasksIndexed = computed(() => {
  // console.log('Computing tasks...')
  let result = new Map()
  let indexTop = new Map()
  for (const [key, value] of epicsIndexed.value) {
    indexTop.set(key, value.length)
  }
  //console.log(indexTop)
  let tasks = props.tasks ? props.tasks : []
  for (let task of tasks) {
    //console.log('task', task)
    if (!stateDisplayLimit.value.has(task.state)) {
      stateDisplayLimit.value.set(task.state, 7)
    }
    let index
    let tasks_by_state = []
    if (indexTop.has(task.state)) {
      index = indexTop.get(task.state)
    } else {
      index = 0
    }
    if (!result.has(task.state)) {
      result.set(task.state, tasks_by_state)
    } else {
      tasks_by_state = result.get(task.state)
    }
    task.displayIndex = index
    index++
    indexTop.set(task.state, index)
    tasks_by_state.push(task)
  }
  //console.log('tasks done: ', result.get('Done'))
  for (const [key, value] of result) {
    stateTasksLength.value.set(key, value.length)
  }
  return result
})

function newTask(state) {
  let idBoard = props.idBoard //tasksIndexed.value.get(state)[0].idBoard
  let hierarchy
  console.log(state.state, idBoard, props.parent)
  if (props.parent == null || (props.parent.idTask == null && props.parent.idEpic == null)) {
    console.log('new root task')
    hierarchy = '0'
  } else {
    console.log('new subtask')
    hierarchy = `${props.parent.hierarchy}.0`
  }
  const params = new URLSearchParams({
    state: state.state,
    idBoard: idBoard,
    hierarchy: hierarchy,
  })
  window.electronAPI.openTaskPage('newTask', `${params}`)
}

function dragOverStateColumn(event) {
  if (event.preventDefault) {
    event.preventDefault()
  }
  //dummy()
  //console.log('dragOverStateColumn', event.currentTarget.id)
  let isValid = dropTargetIsValid(event.currentTarget.id)
  if (isValid) {
    //console.log(`dragover: ${event.currentTarget.id}`)
    let dropTarget = document.getElementById(event.currentTarget.id)
    dropTarget.style.borderWidth = '2px'
    dropTarget.style.borderStyle = 'dash'
    dropTarget.style.borderColor = 'navy'
  }
  return isValid
}

function dragLeaveStateColumn(event) {
  if (event.preventDefault) {
    event.preventDefault()
  }
  let isValid = dropTargetIsValid(event.currentTarget.id)
  if (isValid) {
    //console.log(`dragleave: ${event.currentTarget.id}`)
    let dropTarget = document.getElementById(event.currentTarget.id)
    dropTarget.style.borderWidth = '0px'
    dropTarget.style.borderStyle = 'solid'
    dropTarget.style.borderColor = 'black'
  }
  return isValid
}

// function copyTaskItems(aList, thisId){
//   let result = []
//   for (let item of aList){
//     if (item.idTask !== thisId){
//       result.push(item)
//     }
//   }
//   return result
// }

async function dropOverStateColumn(event) {
  if (event.preventDefault) {
    event.preventDefault()
  }
  //dummy()
  //console.log('dropTask')
  let data = JSON.parse(event.dataTransfer.getData('text/tm2000task'))
  let isValid = dropTargetIsValid(event.currentTarget.id, data)
  let dropTarget = document.getElementById(event.currentTarget.id)
  if (isValid) {
    //console.log(`DROP! task: ${data.id}.state = ${data.state} -> ${dropTarget.id}`)
    let _
    //if (data.kind === 'task') {
    _ = await callApi('POST', `user/boards/${data.board}/tasks/${data.id}/dragged_to`, {
      target: dropTarget.id,
      idBoard: data.board,
    })
    //console.log(dropResult)
  }
  dropTarget.style.borderWidth = '0px'
  dropTarget.style.borderStyle = 'solid'
  dropTarget.style.borderColor = 'black'
}

function dragTask(event, elementId, task, parent) {
  event.dataTransfer.effectAllowed = 'move'
  event.dataTransfer.dropEffect = 'move'

  console.log(elementId)
  let element = document.getElementById(elementId)
  // Build an offscreen clone with the rotation baked in
  const clone = element.cloneNode(true)
  const rect = element.getBoundingClientRect()

  Object.assign(clone.style, {
    position: 'absolute',
    top: '-9999px',
    left: '-9999px',
    width: rect.width + 'px',
    height: rect.height + 'px',
    transform: 'rotate(5deg)',
    transformOrigin: 'center',
    pointerEvents: 'none',
  })

  document.body.appendChild(clone)

  // offsetX/Y = where the cursor sits relative to the ghost
  event.dataTransfer.setDragImage(clone, event.offsetX, event.offsetY)

  console.log('dragTask')
  console.log(task)
  console.log(parent)
  let data = {
    id: task.idTask,
    kind: 'task',
    state: task.state,
    project: task.idProject,
    board: task.idBoard,
  }
  if (parent) {
    if (parent.idTask) {
      data.parentTask = parent.idTask
    } else if (parent.idEpic) {
      data.parentEpic = parent.idEpic
    }
  }
  console.log('drag data')
  console.log(data)
  event.dataTransfer.setData('text/tm2000task', JSON.stringify(data))
  if (parent && parent.idTask) {
    dragInitialState = `task_${parent.idTask}_${task.state.replace(' ', '_')}`
  } else if (parent && parent.idEpic) {
    dragInitialState = `epic_${parent.idEpic}_${task.state.replace(' ', '_')}`
  } else {
    dragInitialState = `main_${task.state.replace(' ', '_')}`
  }
}

function dragEpic(event, epic) {
  event.dataTransfer.effectAllowed = 'move'
  event.dataTransfer.dropEffect = 'move'
  console.log('dragEpic')
  console.log(epic)
  let data = {
    id: epic.idTask,
    kind: 'epic',
    state: epic.state,
    project: epic.idProject,
    board: epic.idBoard,
  }
  console.log('drag data')
  console.log(data)
  event.dataTransfer.setData('text/tm2000task', JSON.stringify(data))
  dragInitialState = `main_${epic.state.replace(' ', '_')}`
}

function dropTargetIsValid(id, data = null) {
  //console.log(`drop1: id != dragInitialState: ${id} != ${dragInitialState}`)
  let differentState = id !== dragInitialState
  if (data) {
    console.log(data)
    let extractor = /(main_|epic_\d+_|task_\d+_)(.+)/
    let match = extractor.exec(id)
    differentState = data.state.replace(' ', '_') !== match[2]
    //console.log(`drop.differentState= ${differentState} = ${data.state.replace(' ','_')} !== ${match[2]}`)
  }
  return (
    (id.startsWith('main_') || id.startsWith('task_') || id.startsWith('epic_')) && differentState
  )
}

function showMore(state) {
  let number = stateDisplayLimit.value.get(state.state)
  stateDisplayLimit.value.set(state.state, number + 10)
  console.log(`show ${number + 10} tasks on ${state.state}`)
}

function showAll(state) {
  let number = stateTasksLength.value.get(state.state)
  stateDisplayLimit.value.set(state.state, number)
  console.log(`show ${number} tasks on ${state.state}`)
}

function showLess(state) {
  let number = stateDisplayLimit.value.get(state.state)
  let limit = number - 10 > 7 ? number - 10 : 7
  stateDisplayLimit.value.set(state.state, limit)
  console.log(`show ${limit} tasks on ${state.state}`)
}

// @dragover="dragOverTask2($event)" @dragleave="dragLeaveTask2($event)" @drop="dropTask2($event)"
</script>

<template>
  <div class="row">
    <div
      v-for="state in states"
      :key="state.state"
      :class="`col stateColumn state_${state.state.replace(' ', '_')}`"
      @dragover="dragOverStateColumn($event)"
      @dragleave="dragLeaveStateColumn($event)"
      @drop="dropOverStateColumn($event)"
      :id="`${idPrefix}_${state.state.replace(' ', '_')}`"
    >
      <div class="stateTitle">
        {{ state.state }}
        <span
          ><small>{{ stateTasksLength.get(state.state) }} </small></span
        >
      </div>
      <div :class="`state_${state.state}`" :id="`container_${state.state.replace(' ', '_')}`">
        <div v-for="epic in epicsIndexed.get(state.state)" :key="epic.idTask">
          <TMEpic
            :id="`epic-card-${epic.idTask}`"
            :epic="epic"
            v-show="epic.displayIndex < stateDisplayLimit.get(state.state) || epic.ghost"
            @go-to-detail-epic="act('goToEpicDetail', epic)"
            @toggle-epic="act('toggleEpic', epic)"
            @select="act('select', epic)"
            @dragstart="dragEpic($event, epic)"
            @dblclick="act('maximize', epic)"
          />
        </div>
        <div v-for="task in tasksIndexed.get(state.state)" :key="task.idTask">
          <TMTask
            :id="`task-card-${task.idTask}`"
            :task="task"
            v-show="
              task.displayIndex < stateDisplayLimit.get(state.state) || task.ghost || task.justAdded
            "
            @dblclick="act('maximize', task)"
            @toggle-detail="act('toggleTask', task)"
            @go-to-detail="act('goToDetail', task)"
            @select="act('select', task)"
            @dragstart="dragTask($event, `task-card-${task.idTask}`, task, parent)"
          />
        </div>
        <div class="newTask" v-if="state.start">
          <a href=":newTask" class="internalLink" @click="newTask(state)" @click.prevent
            >+ Add a new work item</a
          >
        </div>
        <!--div class="newTask" v-if="state.start && parent == null">
          <a href=":newEpic" @click="newEpic(state)" @click.prevent>+ Add a new epic</a>
        </div-->
        <div class="newTask" v-if="stateTasksLength.get(state.state) >= 7">
          Show...
          <span v-if="stateDisplayLimit.get(state.state) <= stateTasksLength.get(state.state)">
            <a href="#more" class="internalLink" @click="showMore(state)" @click.prevent>More</a>
          </span>
          <span v-if="stateDisplayLimit.get(state.state) <= stateTasksLength.get(state.state)">
            &nbsp;|&nbsp;
            <a href="#more" class="internalLink" @click="showAll(state)" @click.prevent>All</a>
          </span>
          <span v-if="stateDisplayLimit.get(state.state) > 7">
            &nbsp;|&nbsp;
            <a href="#less" class="internalLink" @click="showLess(state)" @click.prevent>Less</a>
          </span>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped></style>
