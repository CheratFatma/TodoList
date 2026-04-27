<template>
  <section>
    <sidebarItem></sidebarItem>

    <div
      class="home"
      v-for="todolist in todolists"
      :key="todolist.id"
    >
      <ul>
        <li>
          <label @click="displayTodoList(todolist.name)">
            {{ todolist.name }}
          </label>
        </li>
      </ul>

      <TodoList
        v-show="showToDisplay && toDisplay === todolist.name"
        :id="todolist.name"
      />

      <button
        v-show="showToDisplay && toDisplay === todolist.name"
        @click="removeTodolist(todolist.id)"
      >
        Supprimer
      </button>
    </div>
  </section>
</template>

<script>
import sidebarItem from '@/components/sidebar.vue'
import TodoList from '@/components/TodoList.vue'

export default {
  name: 'Home',

  components: {
    TodoList,
    sidebarItem
  },

  data() {
    return {
      showToDisplay: false,
      toDisplay: '',
      todolists: [
        { id: 1, name: 'Liste 1' },
        { id: 2, name: 'Liste 2' },
        { id: 3, name: 'Liste 3' }
      ]
    }
  },

  methods: {
    removeTodolist(id) {
      this.todolists = this.todolists.filter(t => t.id !== id)
    },

    displayTodoList(id) {
      this.showToDisplay = !this.showToDisplay
      this.toDisplay = id
    }
  }
}
</script>
