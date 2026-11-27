<template>
  <div class="quiz-container">

    <ScoreBoard :winCount="winCount" :loserCount="loserCount" />

    <template v-if="question">

      <main class="quiz-card">

        <div class="quiz-header">
          <span class="quiz-category">SPORTS TRIVIA</span>
          <span class="quiz-tag">Easy</span>
        </div>

        <h1 v-html="question"></h1>

        <div class="answers-list">
          <label
            v-for="(answer, index) in answers"
            :key="index"
            class="answer-option"
            :class="{ selected: chosenAnswer === answer }"
          >
            <input
              :disabled="answersSubmitted"
              type="radio"
              name="options"
              :value="answer"
              v-model="chosenAnswer"
            />

            <span v-html="answer"></span>
          </label>
        </div>

        <button
          v-if="!answersSubmitted"
          @click="submitAnswer"
          class="send"
          type="button"
        >
          Submit answer
        </button>

        <section v-if="answersSubmitted" class="result">

          <h4
            v-if="chosenAnswer === correctAnswer"
            v-html="'Spot on! 🎯 The correct answer is (' + correctAnswer + ').'"
          ></h4>

          <h4
            v-else
            v-html="'Not quite! 😅 The correct answer is (' + correctAnswer + ').'"
          ></h4>

          <button @click="getNewQuestion()" class="send" type="button">
            Next question
          </button>

        </section>

      </main>

    </template>
  </div>
</template>


<script>

import ScoreBoard from './components/ScoreBoard.vue';

export default {

  name: 'App',
  components: {
    ScoreBoard
  },

  data() {
    return {
      question: undefined,
      incorrectAnswers: undefined,
      correctAnswer: undefined,
      chosenAnswer: undefined,
      answersSubmitted: false,
      winCount: 0,
      loserCount: 0
    }
  },

  computed: {
    answers() {
      let answers = [...this.incorrectAnswers];
      answers.splice(Math.round(Math.random() * answers.length), 0,this.correctAnswer);
      return answers;
    }
  },

  methods: {
    submitAnswer() {
      if (this.chosenAnswer === undefined) {
        console.log('Please select an answer.');
        return;
      }

      this.answersSubmitted = true;

      if (this.chosenAnswer === this.correctAnswer) {
        this.winCount++;
        console.log('Correct!');
      } else {
        this.loserCount++;
        console.log('Incorrect!');
      }
    },

    getNewQuestion() {

      this.answersSubmitted = false;
      this.chosenAnswer = undefined;
      this.question = undefined;

      this.axios
      .get('https://opentdb.com/api.php?amount=1&category=21&difficulty=easy')
      .then((response) => {
        this.question = response.data.results[0].question;
        this.incorrectAnswers = response.data.results[0].incorrect_answers;
        this.correctAnswer = response.data.results[0].correct_answer;
        this.chosenAnswer = undefined;
        this.answersSubmitted = false;
      });
    }

  },

  created() {
    this.getNewQuestion();
  }
}

</script>

<style>
body {
  background: #a3d1ff;}

#app {
  font-family: Arial, Helvetica, sans-serif;
  color: #252525;
  -webkit-font-smoothing: antialiased;
  max-width: 800px;
  margin: 25px auto;
  padding: 20px;
  background: #a3d1ff;
}

.quiz-container {
  width: 100%;
}


.quiz-card {
  margin-top: 35px;
  padding: 32px;
  background: #fff;
  border: 1px solid #e5e7eb;
  border-radius: 12px;
}


.quiz-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 25px;
}

.quiz-category {
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 1.2px;
  color: #6b7280;
}

.quiz-tag {
  font-size: 12px;
  padding: 5px 12px;
  background: #eff6ff;
  color: #2563eb;
  border-radius: 20px;
}


.quiz-card h1 {
  font-size: 25px;
  font-weight: 600;
  line-height: 1.5;
  text-align: left;
  color: #202124;
  margin: 0 0 30px;
}

.answers-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.answer-option {
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 16px;
  border: 1px solid #dcdfe4;
  border-radius: 8px;
  text-align: left;
  color: #374151;
  font-size: 16px;
  cursor: pointer;
  transition: border-color 0.15s, background-color 0.15s;
}

.answer-option:hover {
  border-color: #93b4f4;
  background: #f8faff;
}

.answer-option.selected {
  border-color: #2563eb;
  background: #eff6ff;
  color: #1d4ed8;
}

.answer-option input[type="radio"] {
  accent-color: #2563eb;
  width: 17px;
  height: 17px;
  flex-shrink: 0;
  margin: 0;
  cursor: pointer;
}

.answer-option input[type="radio"]:disabled {
  cursor: default;
}

.answer-option:has(input:disabled) {
  cursor: default;
}


button.send {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  margin-top: 24px;
  height: 44px;
  min-width: 150px;
  padding: 0 20px;
  background: #2563eb;
  color: #fff;
  border: 1px solid #2563eb;
  border-radius: 7px;
  font-size: 15px;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.2s;
}

button.send:hover {
  background: #1d4ed8;
}

button.send:active {
  background: #1e40af;
}


.result {
  margin-top: 25px;
  padding: 20px;
  border-top: 1px solid #e5e7eb;
  text-align: left;
}

.result h4 {
  font-size: 16px;
  font-weight: 500;
  line-height: 1.6;
  color: #374151;
  margin: 0;
}


@media (max-width: 600px) {
  #app {
    margin: 20px auto;
    padding: 12px;
  }

  .quiz-card {
    margin-top: 35px;
    padding: 32px;
    background: #fff;
    border: 1px solid #e5e7eb;
    border-radius: 12px;
  }

  .result {
    margin-top: 25px;
    padding: 20px;
    border-top: 1px solid #e5e7eb;
    text-align: left;
  }

  .quiz-card h1 {
    font-size: 21px;
  }

  .answer-option {
    padding: 14px;
    font-size: 15px;
  }

  .quiz-header {
    margin-bottom: 20px;
  }
}


</style>
