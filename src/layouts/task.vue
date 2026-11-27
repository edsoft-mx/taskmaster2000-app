<script setup>
defineOptions({
  name: 'tm-task',
})
import { ref, reactive, defineProps, computed, onMounted, nextTick, watch } from 'vue'
import { callApi, store_configuration } from 'src/common'

const props = defineProps({
  idBoard: Number,
  hierarchy: String,
  // idTask: Number,
  // idSubTask: Number,
  // idEpic: Number,
  //initialState: String,
})

const dialogSearchForTask = ref(false)
const refDescription = ref(null)
const refNotes = ref(null)
const refSelected = ref(null)
const wikiNote = ref('')
const recentTasks = ref([])
//const selectedTask = ref([])

const isNewTask = computed(() => {
  let parts = props.hierarchy ? props.hierarchy.split('.') : ['0']
  return parts[parts.length - 1] === '0'
})

const hierarchyCounter = computed(() => {
  let parts = props.hierarchy ? props.hierarchy.split('.') : []
  return parts.length
})

const isSubTask = computed(() => {
  if (formData.parentTasks == null) {
    return false
  }
  let parent = formData.parentTasks[formData.parentTasks.length - 1]
  return parent.taskType === 'task'
})

const parentIsEpic = computed(() => {
  if (formData.parentTasks == null) {
    return false
  }
  let parent = formData.parentTasks[formData.parentTasks.length - 1]
  return parent.taskType === 'epic'
})

// const hasEpic = computed(() => {
//   let parts = props.hierarchy.split('.')
//   return props.idEpic != null && props.idEpic > 0
// })

const boardData = reactive({
  name: '',
  states: [],
  projects: [],
  projectsMap: new Map(),
  // stateMap: new Map(),
  // hasSubTasks: false,
})

const formData = reactive({
  key: '',
  title: '',
  description: '',
  notes: '',
  project: 0,
  epic: null,
  lookupProjects: [],
  state: '',
  tasksIndex: -1,
  priority: 'normal',
  taskType: 'task',
  dueDate: null,
  estimatedStartDate: null,
  estimatedDuration: null,
  parentTasks: [],

  subTasks: [],
  newSubTaskTitle: '',
  inEdition: false,
  taskRef: null,
  tags: [],
  xtraData: {},
})

// const formOp = ref("")

const boardProjects = ref([])
//const boardAllEpics = ref([])
//const boardProjectEpics = ref([])
const boardStates = ref([])
const taskPriorities = [
  { label: 'Normal', value: 'normal' },
  { label: 'Low', value: 'low' },
  { label: 'Medium', value: 'medium' },
  { label: 'High', value: 'high' },
  { label: 'Critical', value: 'critical' },
]
const taskTypes = reactive([
  { value: 'epic', label: 'Epic' },
  { value: 'task', label: 'Task' },
  { value: 'subtask', label: 'Subtask' },
  { value: 'defect', label: 'Defect' },
  { value: 'idea', label: 'Idea' },
  { value: 'discarded', label: 'Discarded' },
  { value: 'archived', label: 'Archived' },
])

const taskChecklists = computed(() => {
  let result = []
  if (formData.xtraData?.checkLists) {
    for (let cl of formData.xtraData.checkLists) {
      result.push(cl)
    }
  }
  return result
})

const nameOfSubTasks = computed(() => {
  let value = ''
  switch (formData.taskType.value) {
    case 'task':
      value = 'Subtasks'
      break
    case 'epic':
      value = 'Tasks'
      break
    default:
      value = 'n/a'
  }
  return value
})

const taskImages = computed(() => {
  return []
})

const taskAttachments = computed(() => {
  return []
})

let tags = ref([])

function searchParam(key) {
  let sp = new URLSearchParams(location.search)
  //console.log(sp)
  return sp.get(key)
}

async function getData() {
  let apiCallBoard = callApi('GET', `user/boards/${props.idBoard}`)
  let parentBoardData = await apiCallBoard
  boardData.name = parentBoardData.name
  boardData.states = parentBoardData.states

  for (let state of boardData.states) {
    boardStates.value.push({ label: state.state, value: state.state })
  }
  //dummy()
  boardData.projectsMap.clear()
  boardData.projects = parentBoardData.projects
  boardProjects.value = []
  for (let prj of boardData.projects) {
    boardProjects.value.push({
      label: prj.name,
      value: prj.idProject,
    })
    boardData.projectsMap.set(prj.idProject, prj)
  }

  let currentValues = null
  if (props.hierarchy !== '0') {
    //so, this is not a new task or epic at the root level, so let's get all the parents and itself
    formData.parentTasks = await callApi(
      'GET',
      `user/boards/${props.idBoard}/hierarchy/${props.hierarchy}`,
    )
    if (!isNewTask.value) {
      currentValues = formData.parentTasks[formData.parentTasks.length - 1]
      formData.parentTasks.splice(formData.parentTasks.length - 1, 1)
    }
    // console.log("currentValues")
    // console.log(currentValues)
    // console.log("formData.parentTasks")
    // console.log(formData.parentTasks)
  } else {
    formData.parentTasks = null
  }

  if (hierarchyCounter.value > 1) {
    let delCount = 1
    if (isSubTask.value) {
      delCount += 1
    }
    // console.log(
    //   `hierarchyCounter: ${hierarchyCounter.value}, isSubTask?: ${isSubTask.value}, delCount:${delCount}`,
    // )
    taskTypes.splice(0, delCount)
    for (let i = 0; i < boardProjects.value.length; i++) {
      let p = boardProjects.value[i]
      if (p.value !== formData.parentTasks[formData.parentTasks.length - 1].idProject) {
        boardProjects.value[i].disable = true
      }
    }
  }

  let allTags = await callApi('GET', 'user/tags')
  let tags_ = []
  for (let i = 0; i < allTags.length; i++) {
    let p = allTags[i]
    if (p.system) {
      continue
    }
    tags_.push({
      label: p.tag,
      value: p.idTag,
    })
  }
  tags.value = tags_
  let title
  console.log('new task?')
  console.log(isNewTask.value)
  if (isNewTask.value) {
    formData.priority = taskPriorities.find((tp) => tp.label === 'Normal')
    let defaultKind = !isSubTask.value || parentIsEpic.value ? 'task' : 'subtask'
    console.log(`defaultKind: ${defaultKind}`)
    formData.taskType = taskTypes.find((tt) => tt.value === defaultKind)
    //console.log(formData.taskType)
    formData.project = boardProjects.value[0]
    if (!isSubTask.value && !parentIsEpic.value) {
      title = 'New Work Item'
    } else {
      let parent = formData.parentTasks[formData.parentTasks.length - 1]
      formData.project = boardProjects.value.find((p) => p.value === parent.idProject)
      let kind = parent.taskType === 'epic' ? 'task' : 'subtask'
      title = `New ${kind} for ${parent.taskType}: ${parent.key}`
    }
    formData.state = boardStates.value.find((bs) => bs.value === searchParam('state'))
    //console.log('state')
    //console.log(formData.state)
    formData.xtraData = {}
  } else {
    formData.idTask = currentValues.idTask
    formData.project = boardProjects.value.find((p) => p.value === currentValues.idProject)
    formData.key = currentValues.key
    formData.title = currentValues.title
    formData.description = currentValues.description
    formData.notes = currentValues.notes
    formData.state = boardStates.value.find((bs) => bs.value === currentValues.state)
    formData.priority = taskPriorities.find((p) => p.value === currentValues.priority)
    formData.taskType = taskTypes.find((tt) => tt.value == currentValues.taskType)
    formData.estimatedDuration = currentValues.estimatedDuration
    formData.dueDate = currentValues.dueDate
    formData.estimatedStartDate = currentValues.estimatedStartDate
    formData.subTasks = currentValues.subTasks != null ? currentValues.subTasks : []
    formData.taskRef = currentValues
    formData.xtraData = currentValues.xtraData
    if (currentValues.idTags?.length > 0) {
      let selectedTags = tags_.filter((tp) => currentValues.idTags.find((t) => t === tp.value))
      formData.tags = selectedTags
    }
    let parent = formData.parentTasks[formData.parentTasks.length - 1]
    title =
      hierarchyCounter.value === 1
        ? `Edit Work Item ${formData.key}`
        : `Edit ${parent.key}'s subtask ${formData.key}`
  }
  document.title = title
  await loadWikiTasks()
}

let wikiTasksRequestId = 0

async function loadWikiTasks() {
  if (!formData.project?.value) return
  const requestId = ++wikiTasksRequestId
  const text = (wikiNote.value || '').trim()
  const url = text
    ? `user/tasks/search_like?id_project=${formData.project.value}&text=${encodeURIComponent(text)}`
    : `user/tasks/recent_of_project/${formData.project.value}`
  const tasksData = await callApi('GET', url)
  // ignore responses that arrive after a newer request was fired
  if (requestId !== wikiTasksRequestId) return
  recentTasks.value = (tasksData || []).map((task) => ({
    key: task.key,
    title: task.title,
  }))
}

watch(wikiNote, loadWikiTasks)

function addSubtaskEditor() {
  formData.inEdition = true
}

async function addSubtask() {
  // dummy()
  console.log(formData.project.value)
  let stcpy = (' ' + formData.newSubTaskTitle).slice(1)
  // let project = boardData.projectsMap.get(formData.project.value)
  //props.idBoard
  if (stcpy) {
    const searchParams = new URLSearchParams('')
    searchParams.append('text', stcpy)
    searchParams.append('task', formData.idTask)
    let references = await callApi(
      'GET',
      `user/boards/${props.idBoard}/task-reference?` + searchParams.toString(),
    )
    let lines = stcpy.split('\n')
    for (let i = 0; i < lines.length; i++) {
      let line = lines[i]
      if (references[line]) {
        alert(`Moving task ${line} as subtask`)
        formData.subTasks.push({
          idTask: references[line].idTask,
          key: references[line].key,
          title: references[line].title,
          isNew: false,
          isNewReference: true,
          taskType: 'subtask',
          priority: references[line].priority,
          state: references[line].state,
        })
      } else {
        formData.subTasks.push({
          title: line,
          isNew: true,
          isNewReference: false,
          taskType: 'subtask',
          priority: 'normal',
          state: formData.state,
        })
      }
    }
  }
  formData.inEdition = false
  formData.newSubTaskTitle = ''
}

function hideForm() {
  window.close()
}

function cancelOp() {
  hideForm()
}

async function submitForm() {
  console.log(formData)
  //dummy()
  const data = {
    idBoard: props.idBoard,
    hierarchy2: props.hierarchy,
    idTask: formData.idTask,
    title: formData.title,
    description: formData.description,
    notes: formData.notes,
    idProject: formData.project.value,
    state: formData.state.value,
    priority: formData.priority.value,
    taskType: formData.taskType.value,
    dueDate: formData.dueDate,
    estimatedStartDate: formData.estimatedStartDate,
    estimatedDuration: formData.estimatedDuration,
    hasSubTasks: formData.subTasks != null ? formData.subTasks.length > 0 : false,
    subTasks: formData.subTasks,
    tags: formData.tags,
    xtraData: formData.xtraData,
  }
  let result = null
  switch (isNewTask.value) {
    case true:
      if (formData.parentTask != null) {
        let parent = formData.parentTasks[formData.parentTasks.length - 1]
        data.idProject = parent.idProject
      }
      result = await callApi('POST', 'user/tasks', data)
      break
    case false:
      result = await callApi('POST', `user/tasks/${formData.idTask}`, data)
      break
  }
  console.log('POSTed this data:')
  console.log(data)
  if (result) {
    //console.log('exito!')
    hideForm()
  }
}

function editTask(subtask, parentTask) {
  window.electronAPI.openTaskPage(
    `board/${props.idBoard}/task/${parentTask.idTask}/${subtask.idTask}`,
    null,
  )
}

function newChecklist() {
  let counter = 0
  if (formData.xtraData == null) {
    formData.xtraData = {}
  }
  if (formData.xtraData.checkLists == null) {
    formData.xtraData.checkLists = []
  } else {
    counter = formData.xtraData.checkLists.length
  }
  let newChecklist = {
    name: '',
    items: [],
    completed: [],
    id: counter,
  }
  formData.xtraData.checkLists.push(newChecklist)
}

function removeChecklist(checklist) {
  let idx = formData.xtraData.checkLists.indexOf(checklist)
  console.log(idx)
  formData.xtraData.checkLists.splice(idx, 1)
}

function editChecklist(checklist) {
  let idx = formData.xtraData.checkLists.indexOf(checklist)
  let checkList = formData.xtraData.checkLists[idx]
  let txt = ''
  for (let item of checkList.items) {
    txt += item.label + '\n'
  }
  newCheckListItem.value = txt
  checkList.items = []
}

function newImage() {}

function newAttachment() {}

function addItem(checklist) {
  let text = newCheckListItem.value.substring(0)
  let lines = text.split('\n')
  for (let i = 0; i < lines.length; i++) {
    let line = lines[i]
    if (line.trim() === '') {
      continue
    }
    let l = checklist.items.length
    checklist.items.push({
      label: line,
      value: l,
    })
  }
  newCheckListItem.value = ''
}

function editTask2(subtask, cosa2) {
  editTask(subtask, cosa2)
  cosa2.expanded = true
}

const newCheckListItem = ref('')

onMounted(async () => {
  console.log('mounted')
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
})

function checkWikiLinkTrigger(el) {
  //console.log('checkWikiLinkTrigger')
  const caret = el.selectionStart
  const before = el.value.slice(0, caret)
  const m = before.match(/\[\[([^\]\n]*)$/)
  if (!m) {
    dialogSearchForTask.value = false
    //console.log('nada')
    return
  }
  //console.log('yep')
  refSelected.value = el
  dialogSearchForTask.value = true
}

function insertWikiLink(task) {
  const el = refSelected.value
  dialogSearchForTask.value = false
  if (!el) return
  const caret = el.selectionStart
  const before = el.value.slice(0, caret)
  const after = el.value.slice(caret)
  // drop whatever was typed after the opening "[[" and replace it with the link
  const start = before.lastIndexOf('[[') + 2
  const link = `${task.key} | ${task.title}]]`
  el.value = before.slice(0, start) + link + after
  const pos = start + link.length
  el.setSelectionRange(pos, pos)
  // notify q-input so v-model picks up the change
  el.dispatchEvent(new Event('input', { bubbles: true }))
  nextTick(() => {
    el.focus()
    el.setSelectionRange(pos, pos)
  })
  refSelected.value = null
}

async function onDescriptionInput() {
  const el = refDescription.value.getNativeElement()
  checkWikiLinkTrigger(el)
}

async function onNotesInput() {
  const el = refNotes.value.getNativeElement()
  checkWikiLinkTrigger(el)
}
</script>

<template>
  <div id="divFormTask">
    <q-form @submit="submitForm" @reset="clearForm">
      <q-card flat>
        <q-card-section>
          <div style="display: flex">
            <div style="width: 50%; padding-right: 16px">
              <q-select v-model="formData.project" :options="boardProjects" label="Project" />
            </div>
            <div style="width: 50%">
              <span v-for="(item, index) in formData.parentTasks" :key="item.idTask">
                <img :src="`${item.taskType}.png`" style="width: 16px; height: 16px" />
                {{ item.taskType }} - {{ item.key
                }}<span v-if="index < formData.parentTasks.length - 1"> &gt;️ </span>
              </span>
            </div>
          </div>
          <q-input v-model="formData.title" label="Title" type="textarea" autogrow />
          <q-input
            ref="refDescription"
            v-model="formData.description"
            label="Description"
            type="textarea"
            @update:model-value="onDescriptionInput"
          />
          <q-input
            ref="refNotes"
            v-model="formData.notes"
            label="Notes"
            type="textarea"
            @update:model-value="onNotesInput"
          />
          <div style="display: flex">
            <div style="width: 33%; padding-right: 16px">
              <q-select
                v-model="formData.state"
                :options="boardStates"
                label="State"
                :readonly="isNewTask"
              />
            </div>
            <div style="width: 33%; padding-right: 16px">
              <q-select v-model="formData.priority" :options="taskPriorities" label="Priority" />
            </div>
            <div style="width: 33%">
              <q-select
                ref="selTaskType"
                v-model="formData.taskType"
                :options="taskTypes"
                label="Type"
              />
            </div>
          </div>
          <div>
            <q-btn-dropdown color="primary" label="Add..." auto-close>
              <q-list>
                <q-item clickable @click="newChecklist">
                  <q-item-section>
                    <q-item-label>Checklist</q-item-label>
                  </q-item-section>
                </q-item>

                <q-item clickable @click="newImage">
                  <q-item-section>
                    <q-item-label>Image</q-item-label>
                  </q-item-section>
                </q-item>

                <q-item clickable @click="newAttachment">
                  <q-item-section>
                    <q-item-label>Attachment</q-item-label>
                  </q-item-section>
                </q-item>
              </q-list>
            </q-btn-dropdown>
            <div v-for="checklist in taskChecklists" :key="checklist.id">
              <div class="checklist">
                <q-input v-model="checklist.name" label="Checklist Title">
                  <template v-slot:after>
                    <q-icon
                      name="edit"
                      class="cursor-pointer"
                      @click="editChecklist(checklist)"
                    ></q-icon>
                    <q-icon
                      name="close"
                      class="cursor-pointer"
                      color="red"
                      @click="removeChecklist(checklist)"
                    ></q-icon>
                  </template>
                </q-input>
                <q-option-group
                  v-model="checklist.completed"
                  :options="checklist.items"
                  type="checkbox"
                />
                <q-input
                  v-model="newCheckListItem"
                  label="New checklist item(s)"
                  autogrow
                  type="textarea"
                >
                  <template v-slot:append>
                    <q-btn @click="addItem(checklist)">Add</q-btn>
                  </template>
                </q-input>
              </div>
            </div>
            <div v-for="image in taskImages" :key="image.key"></div>
            <div v-for="attachment in taskAttachments" :key="attachment.key"></div>
          </div>
          <q-select v-model="formData.tags" label="Tags" :options="tags" multiple>
            <template v-slot:option="{ itemProps, opt, selected, toggleOption }">
              <q-item v-bind="itemProps">
                <q-item-section>
                  <q-item-label>{{ opt.label }}</q-item-label>
                </q-item-section>
                <q-item-section side>
                  <q-toggle :model-value="selected" @update:model-value="toggleOption(opt)" />
                </q-item-section>
              </q-item>
            </template>
          </q-select>
          <div style="display: flex">
            <div style="width: 33%; padding-right: 16px">
              <q-input v-model="formData.estimatedStartDate" label="Estimated Start Date">
                <template v-slot:prepend>
                  <q-icon name="event" class="cursor-pointer">
                    <q-popup-proxy cover transition-show="scale" transition-hide="scale">
                      <q-date v-model="formData.estimatedStartDate" mask="YYYY-MM-DD">
                        <div class="row items-center justify-end">
                          <q-btn v-close-popup label="Close" color="primary" flat />
                        </div>
                      </q-date>
                    </q-popup-proxy>
                  </q-icon>
                </template>
              </q-input>
            </div>
            <div style="width: 33%; padding-right: 16px">
              <q-input v-model="formData.dueDate" label="Due Date">
                <template v-slot:prepend>
                  <q-icon name="event" class="cursor-pointer">
                    <q-popup-proxy cover transition-show="scale" transition-hide="scale">
                      <q-date v-model="formData.dueDate" mask="YYYY-MM-DD">
                        <div class="row items-center justify-end">
                          <q-btn v-close-popup label="Close" color="primary" flat />
                        </div>
                      </q-date>
                    </q-popup-proxy>
                  </q-icon>
                </template>
              </q-input>
            </div>
            <div style="width: 33%; padding-right: 16px">
              <q-input v-model="formData.estimatedDuration" label="Estimated Duration" />
            </div>
          </div>
          <q-separator />
          <div
            v-if="formData.taskType.value === 'task' || formData.taskType.value === 'epic'"
            style="margin-top: 24px"
          >
            {{ nameOfSubTasks }}:
            <q-list bordered dense>
              <q-item
                v-for="subtask in formData.subTasks"
                :key="subtask.idTask"
                @click="editTask2(subtask, formData.taskRef)"
                :clickable="!subtask.isNew"
                :v-ripple="!subtask.isNew"
              >
                <q-item-section avatar>
                  <q-avatar>
                    <img src="../../public/subtask.png" style="width: 16px; height: 16px" />
                  </q-avatar>
                </q-item-section>
                <q-item-section>
                  <q-item-label lines="2">
                    {{ subtask.key }} - {{ subtask.title }}
                    <q-chip color="primary" dense square size="xs" text-color="white">{{
                      subtask.state
                    }}</q-chip>
                  </q-item-label>
                </q-item-section>
              </q-item>
              <q-item v-if="formData.inEdition">
                <q-item-section avatar>
                  <q-avatar>
                    <img src="/subtask.png?url" style="width: 16px; height: 16px" />
                  </q-avatar>
                </q-item-section>
                <q-item-section>
                  <q-item-label>
                    <q-input
                      v-model="formData.newSubTaskTitle"
                      label="New Subtask or existing task key. (Press ENTER to add several at once)"
                      autogrow
                      type="textarea"
                    >
                      <template v-slot:after>
                        <q-btn
                          label="Add"
                          type="button"
                          size="xs"
                          outline
                          color="primary"
                          @click="addSubtask"
                        />
                      </template>
                    </q-input>
                  </q-item-label>
                </q-item-section>
              </q-item>
            </q-list>
            <q-btn flat type="button" @click="addSubtaskEditor" color="primary">Add Subtask</q-btn>
          </div>
        </q-card-section>

        <q-card-actions align="right">
          <q-btn flat type="submit" color="primary">Submit</q-btn>
          <q-btn flat type="button" @click="cancelOp">Cancel</q-btn>
        </q-card-actions>
      </q-card>
    </q-form>

    <q-dialog v-model="dialogSearchForTask">
      <q-card>
        <q-bar>
          <div>Insert Wikilink</div>
        </q-bar>
        <q-card-section>
          <q-input
            v-model="wikiNote"
            debounce="300"
            autofocus
            label="Search for Tasks (empty to get recent)"
          ></q-input>
        </q-card-section>
        <q-card-section>
          <q-list bordered>
            <q-item
              clickable
              v-ripple
              v-for="task in recentTasks"
              :key="task.key"
              @click="insertWikiLink(task)"
            >
              <q-item-section>{{ task.key }} | {{ task.title }} </q-item-section>
            </q-item>
          </q-list>
        </q-card-section>
      </q-card>
    </q-dialog>
  </div>
</template>

<style scoped>
div.checklist {
  margin: 12px;
  border: lightblue solid 1px;
  padding: 8px;
}
</style>
