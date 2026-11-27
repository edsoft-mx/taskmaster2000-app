<script setup>
defineOptions({
  name: 'tm-board',
})

import {
  ref,
  reactive,
  defineProps,
  watch,
  inject,
  provide,
  computed,
  onMounted,
  onUnmounted,
  //  triggerRef,
  nextTick,
} from 'vue'
import { useQuasar } from 'quasar'
import { callApi, store_configuration, aLinkInterceptor } from 'src/common'
import {
  //  projectMap,
  BoardState,
  BoardProject,
  //  BoardEpic,
  //  BoardTask,
  resetData,
  buildTaskMap,
  //allTaskMap,
  //epicMap,
  //taskIndexMap,
} from 'src/commonObjects'
import TMKanban from 'components/tmKanban.vue'
import TMTaskContainer from 'components/tmTaskContainer.vue'
import TMEpicContainer from 'components/tmEpicContainer.vue'
// import { useUISessionStore } from 'stores/ui_state'

const props = defineProps({
  idBoard: Number,
  showSubTask: Number,
  //showSearchResult: String,
  executeOp: Object,
})

const $q = useQuasar()

function notifyTaskOp(message, type = 'info') {
  $q.notify({ message, type, position: 'bottom-right', timeout: 2500 })
}

// const uiStore = useUISessionStore()
// let previousUIStoreState = {
//   selectedTask: 0,
//   pomodoroSession: 0,
//   pomodoroIndex: 0,
//   task2UpdateState: {id: 0, state: '?'}
// }

const currentBoardId = inject('currentBoardId')
const leftDrawerOpen = inject('leftDrawerOpen')
const filterOutOldFinishedTasks = inject('filterOutOldFinishedTasks')
// TODO: remove rightDrawerHeader, rightDrawerSubtasks, rightDrawerContent, rightDrawerContent2
const rightDrawerOpen = inject('rightDrawerOpen')
// const rightDrawerContent = inject('rightDrawerContent')
// const rightDrawerContent2 = inject('rightDrawerContent2')
// const rightDrawerHeader = inject('rightDrawerHeader')
// const rightDrawerSubtasks = inject('rightDrawerSubtasks')
const headerTitle = inject('headerTitle')
const headerIconShow = inject('headerIconShow')
// let dragInitialState = ''
//const clickPomodoroTimer = inject('clickPomodoroTimer')
const globalSelectedTask = inject('globalSelectedTask')
const daysWithActivity = inject('daysWithActivity')
// ids of tasks with an insert/update currently in flight, to ignore duplicate notifications
const tasksInFlight = new Set()
let allBoardTaskMap = new Map()

const updater = reactive(new Map([['root', 'root_0']]))

const boardData = reactive({
  name: '',
  states: [],
  // workItems: [],
  // workItemMapping: new Map(),
  itemHierarchyMapping: new Map(),
  // tasks: [],
  projects: [],
  taskMap: new Map(),
  //epics: [],
  //  epicTasks: {},
  //  task2domMap: new Map(),
  //  epic2domMap: new Map(),
  //epicTasksMap: new Map(),
})

const boardTasks = reactive({
  rootTasks: [],
})

let epicList = computed(() => {
  let epics = []
  if (boardTasks == null || boardTasks.rootTasks === null) {
    return []
  }
  for (let item of boardTasks.rootTasks) {
    if (item.taskType === 'epic') {
      epics.push(item)
    }
  }
  return epics
})

let taskList = computed(() => {
  let tasks = []
  if (boardTasks == null || boardTasks.rootTasks === null) {
    return []
  }
  for (let item of boardTasks.rootTasks) {
    if (item.taskType !== 'epic') {
      tasks.push(item)
    }
  }
  return tasks
})

// const expandedEpics = computed(() => boardData.epics.filter(t => t.expanded))

const selectedTask = ref(null)
const prevSelectedTask = ref(null)

function updateActivityDate(map, kind, date) {
  let baseDate = date.substring(0, 10).replaceAll('-', '/')
  let state
  if (!map.has(baseDate)) {
    // console.log(`New activity for ${baseDate}`)
    state = {
      start: kind === 'start',
      due: kind === 'due',
    }
    // console.log(state)
  } else {
    state = map.get(baseDate)
    //console.log(`data from ${baseDate}`)
    //console.log(state)
    if (kind === 'start') {
      state.start = true
    }
    if (kind === 'due') {
      state.due = true
    }
  }
  // console.log(`set activity for ${baseDate}`)
  // console.log(state)
  map.set(baseDate, state)
}

// TODO: 2026-10-18 - probably this must be deleted
// function processSubTasks(workItem) {
//   //, taskList
//   if ('subTasks' in workItem) {
//     for (let item of workItem.subTasks) {
//       let taskObject = new BoardTask(item)
//       allBoardTaskMap.set(item.idTask, taskObject)
//       boardData.itemHierarchyMapping.set(taskObject.hierarchy, taskObject.idTask)
//       //taskList.push(taskObject)
//       processSubTasks(item) //, taskList)
//     }
//   }
// }

async function getData() {
  console.log('(board) get data')
  boardData.workItems = []
  // boardData.tasks = []
  // boardData.epics = []
  boardData.states = []
  boardData.projects = []
  // boardData.epicTasks = {}
  resetData()
  // let taskObjects = []
  // let epicObjects = []
  let statesObjects = []
  let projectObjects = []
  let apiCallBoard = callApi('GET', `user/boards/${props.idBoard}`)
  let apiCallBoardTasks = callApi(
    'GET',
    `user/boards/${props.idBoard}/tasks?` +
      `filterOutOldFinishedTasks=${filterOutOldFinishedTasks.value}`,
  )
  // let apiCallBoardEpics = callApi(
  //   'GET',
  //   `user/boards/${props.idBoard}/epics` +
  //     `?filterOutOldFinishedTasks=${filterOutOldFinishedTasks.value}`,
  // )
  let result = await apiCallBoard
  boardData.name = result.name
  for (let state of result.states) {
    statesObjects.push(new BoardState(state))
  }

  for (let project of result.projects) {
    let prj = new BoardProject(project)
    projectObjects.push(prj)
  }

  headerTitle.value = boardData.name
  headerIconShow.value = false

  selectedTask.value = null
  prevSelectedTask.value = null
  globalSelectedTask.value = null
  // boardData.task2domMap.clear()
  // boardData.epic2domMap.clear()
  //allBoardTaskMap.clear()
  let boardTasksAPI = await apiCallBoardTasks
  // console.log('API result')
  // console.log(boardTasksAPI)

  //boardData.taskMap = buildTaskMap(boardTasksAPI.tasks, null)
  // console.log('boardTasks:')
  // console.log(boardTasks.rootTasks)

  allBoardTaskMap.clear()
  allBoardTaskMap = buildTaskMap(boardTasksAPI.tasks, null)
  await window.electronAPI.storeOnGlobalCache(`board-${props.idBoard}`, 'tasks', allBoardTaskMap)
  boardTasks.rootTasks = boardTasksAPI.tasks

  // this was filled on the loop below, now its empty
  let activityMap = new Map()
  for (let task of boardTasksAPI.tasks) setTaskData(task, activityMap)

  // await window.electronAPI.storeOnGlobalCache(`board-${props.idBoard}`, 'tasks', BoardTask.allTasks)
  //await window.electronAPI.storeOnGlobalCache(`board-${props.idBoard}`, 'tasksMap', allTaskMap)
  await window.electronAPI.storeOnGlobalCache(`board-${props.idBoard}`, 'projects', projectObjects)
  //console.log('board data stored on global cache')

  daysWithActivity.value = activityMap
  leftDrawerOpen.value = false
  boardData.states = statesObjects
  boardData.projects = projectObjects
  //console.log('boardData.projects = projectObjects')
  //console.log(boardData.projects)
  //boardData.workItems = boardTasks.tasks
  currentBoardId.value = props.idBoard
}

// function styleForEpicTab(epic){
//   let prj = boardData.projectsMap.get(epic.idProject);
//   return `background-color: ${prj.color}`
// }

// function styleForSuperTask(task){
//   let style = ''
//   if (task === selectedTask.value && task.expanded && task.hasSubTasks){
//     let borderWidth = "4px"
//     style = `border: solid ${borderWidth} ${task.color};`
//   }
//   return style
// }

// function styleForEpic(epic){
//   let style = ''
//   let prj = boardData.projectsMap.get(epic.idProject);
//   if (epic === selectedTask.value && epic.expanded){
//     let borderWidth = "4px"
//     style = `border: solid ${borderWidth} ${prj.color};`
//   }
//   return style
// }
//
// function getTaskMouseOutStyle(task){
//   if (task.idTask){
//     return "this.style.borderStyle='solid'"
//   }
//   else {
//     return "this.style.borderStyle='none'"
//   }
// }

watch(
  () => props.idBoard,
  () => {
    getData()
  },
)

watch(
  () => props.showSubTask,
  (newVal) => {
    viewSubTask(newVal)
  },
)

watch(
  () => props.executeOp,
  async (newVal) => {
    if (newVal.op === 'showTask') {
      await showSearchedTask(newVal.value)
    }
    if (newVal.op === 'updateAndShowTask') {
      await updateTask(newVal.value)
      await showSearchedTask(newVal.value)
    } else if (newVal.op === 'refreshData') {
      let scroll = window.scrollY
      await getData()
      window.scroll(0, scroll)
    }
    // else if (newVal.op==='togglePomodoro'){
    //   clickPomodoroTimer(pomodoroTask)
    // }
    // else if (newVal.op==='pomodoroStartWithPrevious'){
    //   pomodoroStartWithPrevious()
    // }
    // else if (newVal.op==='pomodoroSkip'){
    //   pomodoroSkipToNextSession()
    // }
  },
)

// function getStateId(state){
//   return `container_${state.state.replace(' ', '_')}`;
// }

// function getTasks(state){
//   let stateList = boardData.stateMap.get(state.state)
//   let tasks_without_epic = stateList.filter(task => task.idEpic == null)
//   let epicStateList = boardData.stateMapEpics.get(state.state)
//   // console.log(`Tareas para ${state.state}: ${state_list}`)
//   return epicStateList.concat(tasks_without_epic)
// }
//
// function getEpicTasks(state, epic){
//   // console.log('Epic')
//   // console.log(epic)
//   // console.log('State')
//   // console.log(state)
//   let result = []
//   let tasks4Epic = boardData.epicTasksMap.get(epic.idEpic)
//   // console.log('Epic tasks')
//   // console.log(tasks4Epic)
//   for (let task of tasks4Epic){
//     if (task.state === state.state){
//       result.push(task)
//     }
//   }
//   return result
// }
//
// function getSubTasks(task, state){
//   let result = []
//   for (let sb of task.subTasks){
//     if (sb.state !== state.state){
//       continue
//     }
//     result.push(sb)
//   }
//   return result
// }

async function showSearchedTask(idTask, tryNumber = 1) {
  if (!idTask) {
    return
  }
  console.log('showSearchedTask')
  let task = allBoardTaskMap.has(idTask) ? allBoardTaskMap.get(idTask) : null
  //BoardTask.allTasks.find((t) => t.idTask == idTask)
  if (document.getElementById(`task-card-${idTask}`) != null) {
    //task is visible
    setTimeout(`scrollToTask(${idTask})`, 500)
    if (task != null) {
      showTask(task)
    } else {
      console.log(`could not find task ${idTask}`)
    }
  } else {
    console.log('Task is not visible, trying to show it...')
    if (tryNumber === 1 && task != null) {
      expandAncestors(task)
      await nextTick()
      await showSearchedTask(idTask, 2)
    } else {
      alert('Task is not visible')
    }
  }
}

// expands every ancestor of the task (any depth), so its card becomes visible.
// Walks the reactive tree (boardTasks), not allBoardTaskMap, which holds the raw (non-reactive) objects
function expandAncestors(task) {
  let indexes = getPathForTask(1, task.hierarchy, boardTasks.rootTasks)
  let nodes = boardTasks.rootTasks
  for (let i = 0; i < indexes.length - 1; i++) {
    let node = nodes[indexes[i]]
    node.expanded = true
    nodes = node.subTasks
  }
}

function setTaskData(task, activityMap) {
  //, parentTaskId = null
  //let taskObject = new BoardTask(task, parentTaskId)
  //console.log('setTaskData')
  //console.log(taskObject)
  if (task.dueDate) {
    // console.log(`Set ${task.key}.dueDate = ${task.dueDate}`)
    updateActivityDate(activityMap, 'due', task.dueDate)
  }
  if (task.estimatedStartDate) {
    // console.log(`Set ${task.key}.estimatedStartDate = ${task.estimatedStartDate}`)
    updateActivityDate(activityMap, 'start', task.estimatedStartDate)
  }
  //boardData.task2domMap.set(task.idTask, `task-card-${task.idTask}`)
  if (task?.subTasks != null) {
    for (let subTask of task.subTasks) {
      setTaskData(subTask, activityMap)
      // //boardData.allTasksMap.set(`subtask-card-${task.idTask}-${subTask.idTask}`, subTask)
      // //boardData.task2domMap.set(subTask.idTask, `task-card-${subTask.idTask}`)
      // if (subTask.dueDate) {
      //   // console.log(`Set ${subTask.key}.dueDate = ${subTask.dueDate}`)
      //   updateActivityDate(activityMap, 'due', subTask.dueDate)
      // }
      // if (subTask.estimatedStartDate) {
      //   // console.log(`Set ${subTask.key}.estimatedStartDate = ${subTask.estimatedStartDate}`)
      //   updateActivityDate(activityMap, 'start', subTask.estimatedStartDate)
      // }
    }
  }
  //return taskObject
}

// function getParentIdFromHierarchy(hierarchy) {
//   console.log('getParentIdFromHierarchy')
//   let parentId = null
//   let parts = hierarchy.split('.')
//   if (parts.length <= 1) {
//     return parentId
//   }
//   let count = parts.length - 1
//   let parentPath = ''
//   for (let i = 0; i < count; i++) {
//     if (parentPath !== '') {
//       parentPath += '.'
//     }
//     parentPath += parts[i]
//   }
//   console.log('parentPath', parentPath)
//   if (boardData.itemHierarchyMapping.has(parentPath)) {
//     parentId = boardData.itemHierarchyMapping.get(parentPath)
//   } else {
//     console.log('parentPath not found')
//   }
//   console.log(parentId)
//   return parentId
// }

async function insertTask(idTask) {
  console.log(`Insert task ${idTask}`)
  if (tasksInFlight.has(idTask)) {
    console.log(`Already updating task with id ${idTask}`)
    return
  }
  if (allBoardTaskMap.has(idTask)) {
    console.log('Task already exists')
    return
  }
  tasksInFlight.add(idTask)
  try {
    console.log('Insert Task')
    let activityMap = daysWithActivity.value
    let currentValues = await callApi('GET', `user/boards/${props.idBoard}/tasks/${idTask}`)
    // re-check: the task may have been added (e.g. by a full refresh) while we awaited the API
    if (allBoardTaskMap.has(idTask)) {
      console.log('Task already exists')
      return
    }
    currentValues.justAdded = true
    console.log(currentValues)
    setTaskData(currentValues, activityMap)
    let hparts = currentValues.hierarchy.split('.')
    let parentHierarchy = hparts.slice(0, hparts.length - 1).join('.')
    if (parentHierarchy === '') {
      // root-level task
      boardTasks.rootTasks.push(currentValues)
    } else {
      let indexes = getPathForTask(1, parentHierarchy, boardTasks.rootTasks)
      let pointer = boardTasks.rootTasks
      for (let i = 0; i < indexes.length; i++) {
        if (Array.isArray(pointer)) {
          pointer = pointer[indexes[i]]
        } else {
          pointer = pointer.subTasks[indexes[i]]
        }
      }
      if (pointer?.subTasks == null) {
        pointer.subTasks = []
      }
      pointer.subTasks.push(currentValues)
      pointer.hasSubTasks = true
    }
    allBoardTaskMap.set(idTask, currentValues)
    await window.electronAPI.storeOnGlobalCache(`board-${props.idBoard}`, 'tasks', allBoardTaskMap)
    daysWithActivity.value = activityMap
  } finally {
    tasksInFlight.delete(idTask)
  }

  // let parentId = getParentIdFromHierarchy(currentValues.hierarchy)
  // if (
  //   currentValues.hierarchy.includes('.') &&
  //   // currentValues.hierarchy.startsWith('e') &&
  //   currentValues.hierarchy.split('.').length - 1 === 1
  // ) {
  //   let epicIdx = boardData.workItems.findIndex((t) => t.idTask == parentId)
  //   boardData.workItems[epicIdx].subTasks.push(currentValues)
  //   console.log(`inserted new task ${idTask} into epic or root task ${parentId}`)
  // } else if (!currentValues.hierarchy.includes('.')) {
  //   console.log(`inserted new root task ${idTask}`)
  //   boardData.workItems.push(currentValues)
  // } else if (parentId) {
  //   console.log(`inserted new task at third level... ${idTask}`)
  //   currentValues.parentTaskId = parentId
  //   let parent = boardData.taskMap.get(parentId)
  //   let grandParentId = getParentIdFromHierarchy(parent.hierarchy)
  //   console.log(`inserted new sub-task ${idTask} into parent task ${grandParentId}.${parentId}`)
  //   let epicIdx = boardData.workItems.findIndex((t) => t.idTask == grandParentId)
  //   let taskIdx = boardData.workItems[epicIdx].subTasks.findIndex((t) => t.idTask == parentId)
  //   boardData.workItems[epicIdx].subTasks[taskIdx].subTasks.push(currentValues)
  // }
  console.log('finish updateTask.insert')
}

// TODO: probably not needed any longer (2026-10-18)
// function getWorkItemFromHierarchyParts(hParts, counter) {
//   let slice = hParts.slice(0, counter)
//   let dotPath = slice.join('.')
//   let taskId = boardData.itemHierarchyMapping.get(dotPath)
//   return taskId
// }

function getPathForTask(level, hierarchy, nodes) {
  let partialHierarchy = hierarchy.split('.').slice(0, level).join('.')
  let result = []
  for (let i = 0; i < nodes.length; i++) {
    let task = nodes[i]
    if (task.hierarchy === partialHierarchy) {
      result.push(i)
      if (task.hierarchy === hierarchy) {
        break
      }
      let xtra = getPathForTask(level + 1, hierarchy, task.subTasks)
      result.push(...xtra)
      break
    }
  }
  return result
}

async function updateTask(idTask) {
  if (!idTask) {
    return
  }
  if (tasksInFlight.has(idTask)) {
    console.log(`Already updating task with id ${idTask}`)
    return
  }
  tasksInFlight.add(idTask)
  let currentValues
  try {
    console.log(`Updating task ${idTask}`)
    currentValues = await callApi('GET', `user/boards/${props.idBoard}/tasks/${idTask}`)
    currentValues.justAdded = true
    console.log(currentValues)
    let indexes = getPathForTask(1, currentValues.hierarchy, boardTasks.rootTasks)
    if (indexes.length === 0) {
      console.log(`Task ${idTask} not found on this board, skipping update`)
      return
    }
    let pointer = boardTasks.rootTasks
    for (let i = 0; i < indexes.length - 1; i++) {
      if (Array.isArray(pointer)) {
        pointer = pointer[indexes[i]]
      } else {
        pointer = pointer.subTasks[indexes[i]]
      }
    }
    if (Array.isArray(pointer)) {
      pointer[indexes[indexes.length - 1]] = currentValues
    } else {
      pointer.subTasks[indexes[indexes.length - 1]] = currentValues
    }
    allBoardTaskMap.set(idTask, currentValues)
    await window.electronAPI.storeOnGlobalCache(`board-${props.idBoard}`, 'tasks', allBoardTaskMap)
  } finally {
    tasksInFlight.delete(idTask)
  }
  //let task = BoardTask.allTasks.find((t) => t.idTask === idTask)
  //console.log('updated task:')
  //console.log(pointer[indexes.length - 1])
  // let prevState = task.state

  // task.updateData(currentValues)
  // if (!task.isRoot) {
  //   if (task.parentTask == null) {
  //     console.log("Fixing a possible error due to a missing parent :'(")
  //     let parentId = getParentIdFromHierarchy(task.hierarchy)
  //     let parent = allTaskMap.get(parentId)
  //     task.parentTask = parent
  //   }
  // }
  // let hierarchyParts = task.hierarchy.split('.')
  // let level0Idx
  // let level1Idx
  // let idx, id0, id1, id2
  //
  // switch (hierarchyParts.length) {
  //   case 1:
  //     // root task
  //     console.log('This is a root task')
  //     boardData.workItems = BoardTask.rootTasks.slice()
  //     await nextTick()
  //     break
  //   case 2:
  //     id0 = getWorkItemFromHierarchyParts(hierarchyParts, 1)
  //     id1 = getWorkItemFromHierarchyParts(hierarchyParts, 2)
  //     level0Idx = boardData.workItems.findIndex((t) => t.idTask === id0)
  //     idx = boardData.workItems[level0Idx].subTasks.findIndex((t) => t.idTask === id1)
  //     console.log(`${level0Idx}-${idx}`)
  //     boardData.workItems[level0Idx].subTasks.splice(idx, 1, { ...task, state: task.state })
  //     console.log(`Updating task @ index ${level0Idx}`)
  //     await nextTick()
  //     break
  //   default:
  //     id0 = getWorkItemFromHierarchyParts(hierarchyParts, 1)
  //     id1 = getWorkItemFromHierarchyParts(hierarchyParts, 2)
  //     id2 = getWorkItemFromHierarchyParts(hierarchyParts, 3)
  //     level0Idx = boardData.workItems.findIndex((t) => t.idTask === id0)
  //     level1Idx = boardData.workItems[level0Idx].subTasks.findIndex((t) => t.idTask === id1)
  //     idx = boardData.workItems[level0Idx].subTasks[level1Idx].subTasks.findIndex(
  //       (t) => t.idTask === id2,
  //     )
  //     boardData.workItems[level0Idx].subTasks[level1Idx].subTasks.splice(idx, 1, {
  //       ...task,
  //       state: task.state,
  //     })
  //     break
  // }

  if (currentValues.idTask === selectedTask.value?.idTask) {
    selectedTask.value = null
    globalSelectedTask.value = null
    await nextTick()
    showTask(currentValues)
  }
  console.log('finish updateTask.update')
}

// TODO: reimplement, need to adjust to single root model, instead of relying on idEpic
async function removeTask(idTask) {
  if (!idTask) {
    return
  }
  if (!allBoardTaskMap.has(idTask)) {
    return
  }
  let task = allBoardTaskMap.get(idTask)

  // let hparts = task.hierarchy.split('.')
  // let parentHierarchy = hparts.slice(0, hparts.length - 1).join('.')
  let indexes = getPathForTask(1, task.hierarchy, boardTasks.rootTasks)
  allBoardTaskMap.delete(idTask)
  await window.electronAPI.storeOnGlobalCache(`board-${props.idBoard}`, 'tasks', allBoardTaskMap)
  if (indexes.length === 0) {
    return
  }
  // walk down to the task's parent (stop one level before the task itself)
  let pointer = boardTasks.rootTasks
  for (let i = 0; i < indexes.length - 1; i++) {
    if (Array.isArray(pointer)) {
      pointer = pointer[indexes[i]]
    } else {
      pointer = pointer.subTasks[indexes[i]]
    }
  }
  if (Array.isArray(pointer)) {
    pointer.splice(indexes[indexes.length - 1], 1)
  } else {
    pointer.subTasks?.splice(indexes[indexes.length - 1], 1)
  }

  // let task = BoardTask.allTasks.find((t) => t.idTask === idTask)
  // console.log(task)
  // if (task == null) {
  //   return
  // }

  // let hierarchyParts = task.hierarchy.split('.')
  // let level0Idx
  // let level1Idx
  // let idx
  // switch (hierarchyParts.length) {
  //   case 1:
  //     // root task
  //     console.log('This is a root task')
  //     idx = boardData.workItems.findIndex((t) => t.idTask == task.idTask)
  //     boardData.workItems.splice(idx, 1)
  //     idx = BoardTask.rootTasks.findIndex((t) => t.idTask === idTask)
  //     BoardTask.rootTasks.splice(idx, 1)
  //     break
  //   case 2:
  //     level0Idx = boardData.workItems.findIndex((t) => t.idTask == task.parentTask.idTask)
  //     idx = boardData.workItems[level0Idx].subTasks.findIndex((t) => t.idTask == idTask)
  //     boardData.workItems[level0Idx].subTasks.splice(idx, 1)
  //     break
  //   default:
  //     level0Idx = boardData.workItems.findIndex(
  //       (t) => t.idTask == task.parentTask.parentTask.idTask,
  //     )
  //     level1Idx = boardData.workItems[level0Idx].subTasks.findIndex(
  //       (t) => t.idTask == task.parentTask.idTask,
  //     )
  //     idx = boardData.workItems[level0Idx].subTasks[level1Idx].subTasks.findIndex(
  //       (t) => t.idTask == task.idTask,
  //     )
  //     boardData.workItems[level0Idx].subTasks[level1Idx].subTasks.splice(idx, 1)
  //     break
  // }
  // idx = BoardTask.allTasks.findIndex((t) => t.idTask === idTask)
  // BoardTask.allTasks.splice(idx, 1)
  // if (boardData.taskMap.has(idTask)) {
  //   boardData.taskMap.delete(idTask)
  // }

  //   if (task.hierarchy.includes('.') && !task.hierarchy.startsWith('e')) {
  //     console.log('This is a subtask, parent is a root task.')
  //     let ptIdx = boardData.workItems.findIndex((t) => t.idTask == task.parentTask.idTask)
  //     let tIdx = boardData.workItems[ptIdx].subTasks.findIndex((t) => t.idTask == task.idTask)
  //     boardData.workItems[ptIdx].subTasks.splice(tIdx, 1)
  //     console.log(`Updating task @ index ${ptIdx}`)
  //     await nextTick()
  //   } else if (task.isRoot) {
  //     console.log('This is a root task')
  //     let tIdx = boardData.workItems.findIndex((t) => t.idTask == task.idTask)
  //     boardData.workItems.splice(tIdx, 1)
  //     await nextTick()
  //   } else if (task.parentTask == null && task.idEpic != null && !task.isRoot) {
  //     console.log('This is an Epic task, searching parent epic...')
  //     let epic = boardData.epics.find((e) => e.idEpic === task.idEpic)
  //     console.log('found epic')
  //     console.log(epic)
  //     let tIdx = epic.subTasks.findIndex((t) => t.idTask == task.idTask)
  //     epic.subTasks.splice(tIdx, 1)
  //     await nextTick()
  //   } else if (task.parentTask != null && task.parentTask.idEpic != null && !task.isRoot) {
  //     console.log('This is a subtask, which parent task has an epic')
  //     let epic = boardData.epics.find((e) => e.idEpic === task.parentTask.idEpic)
  //     console.log('found epic', epic)
  //     let ptask = epic.subTasks.find((t) => t.idTask == task.parentTask.idTask)
  //     console.log('found parent task', ptask)
  //     let tIdx = ptask.subTasks.findIndex((t) => t.idTask == task.idTask)
  //     ptask.subTasks.splice(tIdx, 1)
  //   } else {
  //     console.log("don't know which kind of task is this")
  //   }
  //   if (task.idTask === selectedTask.value?.idTask) {
  //     selectedTask.value = null
  //     globalSelectedTask.value = null
  //     await nextTick()
  //   }
  //   let taskIdx = BoardTask.allTasks.findIndex((t) => t.idTask === idTask)
  //   BoardTask.allTasks.splice(taskIdx, 1)
  //   console.log('finish updateTask.delete')
  // }
}

//TODO: reimplement, it depends on deprecated idEpic
function viewSubTask(subTask) {
  console.log('viewSubTask')
  console.log(subTask)
  if (selectedTask.value.idEpic) {
    selectedTask.value.expanded = true
    setTimeout(`scrollToEpic(${selectedTask.value.idEpic})`, 500)
    let tasks = boardData.epicTasksMap.get(selectedTask.value.idEpic)
    let subtaskPointer = tasks.find((st) => st.idTask === subTask)
    selectedTask.value = subtaskPointer
    globalSelectedTask.value = selectedTask.value
    showTask(subtaskPointer)
    return
  }
  selectedTask.value.expanded = true
  setTimeout(`scrollToTask(${selectedTask.value.idTask})`, 500)
  //scrollToTask(selectedTask.value.idTask)
  let subtaskPointer = selectedTask.value.subTasks.find((st) => st.idTask === subTask)
  selectedTask.value = subtaskPointer
  globalSelectedTask.value = selectedTask.value
  showTask(subtaskPointer)
}

function addClassToTask(task, classTask) {
  let el
  if (task.taskType !== 'epic') {
    el = document.getElementById(`task-card-${task.idTask}`)
  } else {
    el = document.getElementById(`epic-card-${task.idTask}`)
  }
  if (el != null) {
    el.classList.add(classTask)
  }
}

function removeClassFromTask(task, classTask) {
  let el
  if (task.taskType !== 'epic') {
    el = document.getElementById(`task-card-${task.idTask}`)
  } else {
    el = document.getElementById(`epic-card-${task.idTask}`)
  }
  if (el != null) {
    el.classList.remove(classTask)
  }
}

function showTask(task, openRightDrawer = true) {
  // console.log('showTask')
  // console.log(task)
  if (openRightDrawer) {
    rightDrawerOpen.value = true
  }
  if (prevSelectedTask.value && prevSelectedTask.value != task) {
    removeClassFromTask(prevSelectedTask.value, 'selectedTask')
  }
  selectedTask.value = task
  globalSelectedTask.value = selectedTask.value
  addClassToTask(task, 'selectedTask')
  prevSelectedTask.value = task
}

async function toggleTask(task) {
  task.expanded = !task.expanded
  let data = { expanded: task.expanded, idBoard: props.idBoard }
  await callApi('POST', `user/tasks/${task.idTask}`, data)
  if (task.expanded) {
    //if (task.hasSubTasks && task.expanded) {
    setTimeout(`scrollToTask(${task.idTask})`, 500)
    //}
  }
}

async function goToParent(task) {
  setTimeout(`scrollToTask(${task.idTask}, true)`, 500)
  showTask(task)
}

async function goToSuperTask(task) {
  //let data = {expanded: task.expanded, idBoard: props.idBoard}
  if (task.expanded) {
    setTimeout(`scrollToTask(${task.idTask})`, 500)
  }
  showTask(task)
}

async function toggleEpic(epic) {
  // let idx = boardData.epics.indexOf(epic)
  epic.expanded = !epic.expanded
  //boardData.epics[idx].expanded = !boardData.epics[epic].expanded
  console.log('toggleEpic')
  console.log(epic)
  let data = { expanded: epic.expanded, idBoard: props.idBoard, idProject: epic.idProject }
  await callApi('POST', `user/tasks/${epic.idTask}`, data)
  if (epic.expanded) {
    //if (task.hasSubTasks && task.expanded) {
    setTimeout(`scrollToEpic(${epic.idTask})`, 500)
    //}
  }
}

async function goToEpicDetail(epic) {
  // let idx = boardData.epics.indexOf(epic)
  setTimeout(`scrollToEpic(${epic.idTask})`, 500)
}

async function goToEpicParent(epic) {
  // let idx = boardData.epics.indexOf(epic)
  setTimeout(`scrollToEpic(${epic.idTask}, true)`, 500)
}

const offRefresh = window.electronAPI.onRefresh(async () => {
  let scroll = window.scrollY
  console.log(scroll)
  await getData()
  window.scroll(0, scroll)
  console.log(window.scrollY)
})

const offTaskUpdate = window.electronAPI.onTaskUpdate(async (idTask, idProject, op) => {
  console.log(`got signal of an updated/inserted/moved task: ${idTask}`)
  if (idProject > 0) {
    let pIdx = boardData.projects.findIndex((p) => p.idProject === idProject)
    if (pIdx < 0) {
      console.log(`Project ${idProject} not found on this board`)
      return
    }
  }
  if (op === 'INSERT') {
    await insertTask(idTask)
    notifyTaskOp(`Inserted task #${idTask}`, 'positive')
  } else if (op === 'DELETE') {
    console.log('Not implemented yet')
    notifyTaskOp(`Deleted task #${idTask}`, 'warning')
  } else if (op === 'MOVE') {
    console.log('Moving...')
    await removeTask(idTask)
    console.log('Removed...')
    await insertTask(idTask)
    notifyTaskOp(`Moved task #${idTask}`)
  } else {
    await updateTask(idTask)
    notifyTaskOp(`Updated task #${idTask}`)
  }
})

// //TODO: refactor, get rid of idEpic, epic2domMap logic
// window.electronAPI.onEpicUpdate(async (idEpic, idProject, op) => {
//   console.log(`got signal of an updated/inserted epic: ${idEpic}`)
//   if (idProject > 0) {
//     let pIdx = boardData.projects.findIndex((p) => p.idProject === idProject)
//     if (pIdx < 0) {
//       console.log(`Project ${idProject} not found on this board`)
//       return
//     }
//   }
//   let currentValues = await callApi('GET', `user/boards/${props.idBoard}/epics/${idEpic}`)
//   currentValues.justAdded = true
//   if (op === 'INSERT') {
//     console.log('Epic inserted: Not implemented yet')
//     currentValues.expanded = true
//     let epicObject = new BoardEpic(currentValues)
//     let epicObjects = boardData.epics
//     epicObjects.push(epicObject)
//     boardData.epic2domMap.set(currentValues.idEpic, `epic-card-${currentValues.idEpic}`)
//     boardData.epics = epicObjects
//   } else if (op === 'DELETE') {
//     console.log('Not implemented yet')
//   } else {
//     console.log('Epic updated: Not implemented yet')
//     let pIdx = boardData.epics.findIndex((e) => e.idEpic === idEpic)
//     let epic = boardData.epics[pIdx]
//     epic.description = currentValues.description
//     epic.epic = currentValues.epic
//     epic.priority = currentValues.priority
//     epic.state = currentValues.state
//     boardData.epics[pIdx] = epic
//   }
// })

onUnmounted(async () => {
  console.log('board.unmounted')
  offRefresh()
  offTaskUpdate()
})

onMounted(async () => {
  console.log('board.mounted')
  let config = await window.electronAPI.getConfiguration()
  if (config) {
    console.log('Loaded configuration')
    //console.log(config)
    if (!config) {
      return
    }
    store_configuration(config)
  }
  await getData()
  document.addEventListener('click', async (event) => {
    let cancel = await aLinkInterceptor(event, props.idBoard)
    if (cancel) {
      event.preventDefault()
    }
  })
})

// function getRandomAlphanumeric() {
//   const characters = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789'
//   const randomIndex = Math.floor(Math.random() * characters.length)
//   return characters.charAt(randomIndex)
// }

async function maximizeTask(task) {
  window.electronAPI.openTaskInTab(task.idTask, task.key, props.idBoard)
}

// handlers used by tmKanban / TMEpicContainer / TMTaskContainer at any nesting level
provide('boardActions', {
  select: showTask,
  maximize: maximizeTask,
  toggleTask,
  goToDetail: goToSuperTask,
  goToParent,
  toggleEpic,
  goToEpicDetail,
  goToEpicParent,
})
</script>

<template>
  <div id="mainContainer" class="boardMainContainer">
    <TMKanban
      idPrefix="main"
      :key="updater.get('root')"
      ref="rootKanban"
      :id-board="props.idBoard"
      :epics="epicList"
      :tasks="taskList"
      :states="boardData.states"
    />
    <!-- epics (level 0 only) are shown before tasks -->
    <template v-for="epic in epicList" :key="epic.idTask">
      <TMEpicContainer
        v-if="epic.expanded"
        :states="boardData.states"
        :epic="epic"
        :id-board="props.idBoard"
      />
    </template>
    <template v-for="task in taskList" :key="task.idTask">
      <TMTaskContainer
        v-if="task.expanded && task.subTasks?.length > 0"
        :states="boardData.states"
        :task="task"
        :id-board="props.idBoard"
      />
    </template>
  </div>
</template>

<style scoped>
div.boardMainContainer {
  position: relative;
}

div.close-btn {
  position: absolute;
  right: 10px;
  top: 20px;
}

div.maxiTask {
  width: 100%;
  height: 100%;
  padding: 16px;
  position: relative;
}

button.buttonTaskAction3 {
  padding: 0;
  margin: 0;
  height: 22px;
  color: #707070;
}
</style>
