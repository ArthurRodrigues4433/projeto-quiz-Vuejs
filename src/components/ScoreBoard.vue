<template>
    <div class="scoreboard">
        <div class="player">
            <h2>Player</h2>
            <span class="score">{{ winCount }}</span>
            <span class="status">You</span>
        </div>

        <div class="divider">
            <span>VS</span>
        </div>

        <div class="computer">
            <h2>Computer</h2>
            <span class="score">{{ loserCount }}</span>
            <span class="status">AI</span>
        </div>
    </div>

</template>

<script>
    export default {
        props: ['winCount', 'loserCount'],
    }

</script>

<style scoped>

.scoreboard {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 15px;
  max-width: 500px;
  margin: auto;
  padding: 30px;
  background: #1e293b;
  color: white;
  border-radius: 20px;
  font-family: Arial, sans-serif;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
}

.player,
.computer {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
  flex: 1;
}

.icon {
  font-size: 40px;
}

.player h2,
.computer h2 {
  margin: 0;
  font-size: 20px;
}

.score {
  font-size: 60px;
  font-weight: bold;
}

.player .score {
  color: #38bdf8;
}

.computer .score {
  color: #f87171;
}

.status {
  padding: 5px 14px;
  border-radius: 20px;
  font-size: 13px;
  background: #334155;
  color: #cbd5e1;
}

.divider {
  display: flex;
  align-items: center;
  justify-content: center;
}

.divider span {
  font-size: 18px;
  font-weight: bold;
  color: #facc15;
  background: #334155;
  padding: 12px;
  border-radius: 50%;
}

@media (max-width: 480px) {
  .scoreboard {
    gap: 15px;
    padding: 20px 10px;
  }

  .score {
    font-size: 45px;
  }

  .player h2,
  .computer h2 {
    font-size: 16px;
  }
}
</style>