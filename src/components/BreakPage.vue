# BreakPage.vue

<!-- ====================================
TRANSPARENCY
This code was developed using the help of AI. The model used: 
OpenAI.(2026). ChatGPT (GPT -5.6 Luna). [Large language model]. https.://chatgpt.com
OpenAI.(2026). ChatGPT (GPT -6). [Large language model]. https.://chatgpt.com 

PLEASE ADD HERE OTHER MODELS THAT ARE USED WHEN DEVELPING THIS CODE FURTHER: 

    ======================================== -->
    
```vue
<template>
  <div class="page">

    <h1>Pause</h1>

    <p>
      Sie haben den ersten Teil des Experiments abgeschlossen.
    </p>

    <p>
      Machen Sie gerne eine kurze Pause.
    </p>

    <p class="instruction">
      Drücken Sie die Taste <strong>B</strong>,
      um mit dem zweiten Block fortzufahren.
    </p>

    <p>
      Die Pause endet automatisch in:
    </p>

    <h2>{{ formattedRemainingTime }}</h2>

  </div>
</template>

<script>
export default {
  name: 'BreakPage',

  data() {
    return {
      remainingSeconds: 300,
      breakEndsAt: null,
      timerId: null,
      hasContinued: false
    }
  },

  mounted() {

    console.log("BreakPage ist geladen")

    // --------------------------------------------
    // Start 5-minute countdown
    // --------------------------------------------

    this.breakEndsAt =
      Date.now() + 5 * 60 * 1000

    this.updateCountdown()

    this.timerId = window.setInterval(() => {
      this.updateCountdown()
    }, 1000)

    // --------------------------------------------
    // Keyboard listener
    // --------------------------------------------

    window.addEventListener(
      'keydown',
      this.handleKeydown
    )

  },

  beforeDestroy() {

    // Stop countdown
    if (this.timerId !== null) {
      clearInterval(this.timerId)
    }

    // Remove keyboard listener
    window.removeEventListener(
      'keydown',
      this.handleKeydown
    )

  },

  computed: {

    formattedRemainingTime() {

      const minutes =
        Math.floor(this.remainingSeconds / 60)

      const seconds =
        this.remainingSeconds % 60

      return [
        String(minutes).padStart(2, '0'),
        String(seconds).padStart(2, '0')
      ].join(':')

    }

  },

  methods: {

    // --------------------------------------------
    // Update countdown
    // --------------------------------------------

    updateCountdown() {

      const remainingMs =
        this.breakEndsAt - Date.now()

      this.remainingSeconds =
        Math.max(
          0,
          Math.ceil(remainingMs / 1000)
        )

      // Automatically continue after 5 minutes
      if (remainingMs <= 0) {
        this.continueToNextBlock()
      }

    },

    // --------------------------------------------
    // Keyboard shortcut B
    // --------------------------------------------

    handleKeydown(event) {

      if (
        event.key === 'b' ||
        event.key === 'B'
      ) {
        this.continueToNextBlock()
      }

    },

    // --------------------------------------------
    // Continue to block 2
    // --------------------------------------------

    continueToNextBlock() {

      // Prevent multiple transitions
      if (this.hasContinued) {
        return
      }

      this.hasContinued = true

      // Stop countdown
      if (this.timerId !== null) {
        clearInterval(this.timerId)
        this.timerId = null
      }

      // Remove keyboard listener
      window.removeEventListener(
        'keydown',
        this.handleKeydown
      )

      // Notify App.vue
      this.$emit('next')

    }

  }

}
</script>

<style scoped>
.page {
  max-width: 700px;
  margin: 60px auto;
  text-align: center;
  font-family: Arial, sans-serif;
}

.instruction {
  margin-top: 30px;
  padding: 12px 28px;
  font-size: 18px;
}
</style>
```
