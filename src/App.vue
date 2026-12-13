
<script setup>
import { ref, computed, onMounted } from 'vue'

// Our sample lesson information
const lessons = ref([])

const isLoading = ref(true)
const errorMessage = ref('')
const teachers = ref([])
const selectedTeacher = ref('')
const teacherLessons = ref([])

async function fetchLessons() {
  try {
    const response = await fetch('https://m01128443-after-school-backend.onrender.com/lessons')

    if (!response.ok) {
      throw new Error('Failed to load lessons')
    }


    lessons.value = await response.json()
    
    searchResults.value = lessons.value

  } catch (error) {
    console.error('Error fetching lessons:', error)
    errorMessage.value = 'Unable to load lessons. Please try again.'

  } finally {
    isLoading.value = false
  }
}

onMounted(() => {
  fetchLessons()
  fetchTeachers()
})

async function fetchTeachers() {
  try {
    const response = await fetch(
      'https://m01128443-after-school-backend.onrender.com/teachers'
    )

    if (!response.ok) {
      throw new Error('Failed to fetch teachers')
    }

    teachers.value = await response.json()
  } catch (error) {
    console.error('Error fetching teachers:', error)
  }
}


async function fetchTeacherLessons() {
  if (!selectedTeacher.value) {
    teacherLessons.value = []
    return
  }

  try {
    const [firstName, lastName] = selectedTeacher.value.split('|')

    const response = await fetch(
      `https://m01128443-after-school-backend.onrender.com/teachers/${encodeURIComponent(firstName)}/${encodeURIComponent(lastName)}`
    )

    if (!response.ok) {
      throw new Error('Failed to fetch teacher lessons')
    }

    teacherLessons.value = await response.json()
  } catch (error) {
    console.error('Error fetching teacher lessons:', error)
  }
}


// Which lesson attribute should we sort by?
const sortBy = ref('subject')

// Which direction should we sort?
const sortOrder = ref('asc')
const searchQuery = ref('')

const searchResults = ref([])


let searchTimeout
let latestSearchRequest = 0

async function searchLessons() {
  clearTimeout(searchTimeout)

  const search = searchQuery.value.trim()
  const requestId = ++latestSearchRequest

  if (!search) {
    searchResults.value = lessons.value
    return
  }

  searchTimeout = setTimeout(async () => {
    try {
      const response = await fetch(
        `https://m01128443-after-school-backend.onrender.com/search/${encodeURIComponent(search)}`
      )

      if (!response.ok) {
        throw new Error('Search failed')
      }

      const results = await response.json()

      // Ignore an older response if a newer search was made
      if (requestId === latestSearchRequest) {
        searchResults.value = results
        errorMessage.value = ''
      }

    } catch (error) {
      if (requestId === latestSearchRequest) {
        console.error('Search error:', error)
        errorMessage.value = 'Unable to search lessons. Please try again.'
      }
    }
  }, 300)
}


// Stores the lessons added to the cart
const cart = ref([])
const showCart = ref(false)

const customerName = ref('')
const customerPhone = ref('')
const orderMessage = ref('')
const cartMessage = ref('')

const isCheckoutValid = computed(() => {
  const nameIsValid = /^[A-Za-z ]+$/.test(customerName.value.trim())

  const phoneIsValid = /^[0-9]+$/.test(customerPhone.value)

  return nameIsValid && phoneIsValid
})


async function checkout() {
  if (!isCheckoutValid.value || cart.value.length === 0) return

  try {
    const order = {
      customerName: customerName.value.trim(),
      customerPhone: customerPhone.value,
      lessons: cart.value.map(lesson => ({
        lessonId: lesson._id,
        subject: lesson.subject,
        price: lesson.price
      })),
      total: cart.value.reduce((sum, lesson) => sum + lesson.price, 0)
    }

    const response = await fetch('https://m01128443-after-school-backend.onrender.com/orders', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify(order)
    })

    const result = await response.json()

    if (!response.ok) {
      throw new Error(result.message || 'Order failed')
    }


        // Update available spaces in MongoDB
    const lessonsToUpdate = [
      ...new Map(cart.value.map(lesson => [lesson._id, lesson])).values()
    ]

    for (const lesson of lessonsToUpdate) {
      const updateResponse = await fetch(
        `https://m01128443-after-school-backend.onrender.com/lessons/${lesson._id}`,
        {
          method: 'PUT',
          headers: {
            'Content-Type': 'application/json'
          },
          body: JSON.stringify({
            spaces: lesson.spaces
          })
        }
      )

  if (!updateResponse.ok) {
    throw new Error('Lesson spaces could not be updated.')
  }
}

    orderMessage.value = `Thank you, ${customerName.value}! Your order has been received.`
    cart.value = []
    customerName.value = ''
    customerPhone.value = ''

    await fetchLessons()

  } catch (error) {
    console.error('Checkout error:', error)
    orderMessage.value = 'Unable to place your order. Please try again.'
  }
  }


function addToCart(lesson) {
  if (lesson.spaces > 0) {
    cart.value.push(lesson)
    lesson.spaces--

    cartMessage.value = `${lesson.subject} successfully added to your cart!`
  } else {
    cartMessage.value = 'Sorry, no spaces available for this lesson.'
  }
}


function removeFromCart(index) {
  const lesson = cart.value[index]

  lesson.spaces++

  cart.value.splice(index, 1)
}


const sortedLessons = computed(() => {
  const filtered = [...searchResults.value]

  filtered.sort((a, b) => {
    const first = a[sortBy.value]
    const second = b[sortBy.value]

    if (typeof first === 'string') {
      return sortOrder.value === 'asc'
        ? first.localeCompare(second)
        : second.localeCompare(first)
    }

    return sortOrder.value === 'asc'
      ? first - second
      : second - first
  })

  return filtered
})


</script>

<template>
  <div class="app">

    <!-- Navigation -->
    <header class="navbar">
      <div class="logo">LittleSteps<span>.</span></div>

      <nav>
        <a href="#">Lessons</a>
        <a href="#">About</a>
      </nav>

<button
  class="cart-button"
  :disabled="cart.length === 0 && !showCart"
  @click="showCart = !showCart">
  🛒 Cart ({{ cart.length }})
</button> 

   </header>

    <!-- Page introduction -->
    <main class="container">
      <section class="intro">
        <p class="eyebrow">LEARN • PLAY • GROW</p>
        <h1>Find your next favourite class.</h1>
        <p>Explore exciting activities and discover something new.</p>
      </section>

      <!-- Search and sorting -->
      <section class="controls">
        <input
          type="text"
          v-model="searchQuery"
          @input="searchLessons"
          placeholder="Search for a class..."
        />


<select v-model="sortBy">
  <option value="subject">Sort by Subject</option>
  <option value="location">Sort by Location</option>
  <option value="price">Sort by Price</option>
  <option value="spaces">Sort by Available Spaces</option>
</select>

<select v-model="sortOrder">
  <option value="asc">Ascending</option>
  <option value="desc">Descending</option>
</select>      



</section>


<!-- Teachers Section -->
<section class="teacher-section">
  <h2>Find Lessons by Teacher</h2>

  <select v-model="selectedTeacher" @change="fetchTeacherLessons">
    <option value="">Select a teacher</option>

    <option
      v-for="teacher in teachers"
      :key="teacher.firstName + teacher.lastName"
      :value="teacher.firstName + '|' + teacher.lastName"
    >
      {{ teacher.firstName }} {{ teacher.lastName }}
    </option>
  </select>

  <div v-if="selectedTeacher">
    <h3>Lessons taught</h3>

    <p v-if="teacherLessons.length === 0">
      No lessons found for this teacher.
    </p>

    <ul v-else>
      <li v-for="lesson in teacherLessons" :key="lesson._id">
        {{ lesson.subject }} — {{ lesson.location }}
      </li>
    </ul>
  </div>
</section>



<!-- Cart Section -->
<section v-if="showCart" class="lessons-section">  
  <h2>Your Shopping Cart</h2>


<div v-if="cart.length > 0" class="checkout-form">
  <h3>Customer Details</h3>

<div>
  <label>Your Name</label>
  <input
    type="text"
    v-model="customerName"
    placeholder="Enter your full name"
  />

  <p class="error" v-if="customerName && !/^[A-Za-z ]+$/.test(customerName.trim())">
    Please enter letters only.
  </p>
</div>

<div>
  <label>Phone Number</label>
  <input
    type="tel"
    v-model="customerPhone"
    placeholder="Enter your phone number"
  />

  <p class="error" v-if="customerPhone && !/^[0-9]+$/.test(customerPhone)">
    Please enter numbers only.
  </p>
</div>


  <button class="add-button"
  :disabled="!isCheckoutValid"
  @click="checkout">
    Checkout
  </button>


</div>

  <p v-if="orderMessage" class="success-message">
  {{ orderMessage }}
</p>


  <div v-for="(lesson, index) in cart" :key="index" class="lesson-card">
    <h3>{{ lesson.subject }}</h3>
    <p> {{ lesson.location }}</p>
    <p>Rs {{ lesson.price }}</p>

    <button @click="removeFromCart(index)">
    Remove
  </button>
  </div>

</section>


      <!-- Lesson cards -->
  <section v-if="!showCart" class="lessons-section">
    <h2>Available Classes</h2>

    <div class="lesson-grid">
      <article
        class="lesson-card"
        v-for="lesson in sortedLessons"
        :key="lesson._id"
      >
    <img
      v-if="lesson.image"
      :src="`https://m01128443-after-school-backend.onrender.com/images/${encodeURIComponent(lesson.image)}`"
      :alt="`${lesson.subject} class`"
      class="lesson-image"
    />


            <h3>{{ lesson.subject }}</h3>

            <p> {{ lesson.location }}</p>

            <p>Rs {{ lesson.price }}</p>

            <p>{{ lesson.spaces }} spaces available</p>

            <button
              class="add-button"
              :disabled="lesson.spaces === 0"
              @click="addToCart(lesson)">
              Add to Cart
            </button>

          </article>
        </div>
      </section>
    </main>

  </div>
</template>




<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #faf9f6;
  color: #202b46;
}

.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 22px 7%;
  background: white;
  border-bottom: 1px solid #eee;
}

.logo {
  font-size: 24px;
  font-weight: bold;
}

.logo span {
  color: #d68b48;
}

nav {
  display: flex;
  gap: 28px;
}

nav a {
  text-decoration: none;
  color: #202b46;
}

button {
  cursor: pointer;
}

.cart-button,
.add-button {
  background: #202b46;
  color: white;
  border: none;
  padding: 12px 20px;
  border-radius: 8px;
}

.container {
  max-width: 1200px;
  margin: auto;
  padding: 40px 24px;
}

.intro {
  margin-bottom: 35px;
}

.eyebrow {
  color: #d68b48;
  letter-spacing: 2px;
  font-weight: bold;
}

.intro h1 {
  font-size: 38px;
  margin-bottom: 10px;
}

.intro p {
  color: #697386;
}

.controls {
  display: flex;
  gap: 15px;
  margin-bottom: 40px;
}

.controls input,
.controls select {
  padding: 14px;
  border: 1px solid #ddd;
  border-radius: 8px;
  background: white;
}

.controls input {
  flex: 1;
}

.lessons-section h2 {
  margin-bottom: 24px;
}

.lesson-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 22px;
}

.lesson-card {
  background: white;
  border: 1px solid #eee;
  border-radius: 14px;
  padding: 24px;
}

.lesson-image {
  width: 100%;
  height: 180px;
  object-fit: cover;
  border-radius: 10px;
  margin-bottom: 15px;
}

.lesson-card h3 {
  font-size: 20px;
}

.lesson-card p {
  color: #697386;
}

.add-button {
  width: 100%;
  margin-top: 12px;
}

.add-button:disabled {
  background: #aaa;
  cursor: not-allowed;
}

@media (max-width: 750px) {
  .lesson-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .controls {
    flex-direction: column;
  }

  .navbar {
    padding: 18px;
  }

  .intro h1 {
    font-size: 30px;
  }
}

.error {
  color: red;
  font-size: 13px;
  margin-top: 5px;
}

.success-message {
  color: green;
  font-weight: bold;
  margin-top: 15px;
}

@media (max-width: 480px) {
  .lesson-grid {
    grid-template-columns: 1fr;
  }

  nav {
    gap: 12px;
  }
}
</style>
