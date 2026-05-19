<template>
  <div class="game-stage">
    <!-- Read values from our Vuex store getters -->
    <div class="score-display">
      Score: {{ currentScore }} | Level: {{ currentDifficulty }}
    </div>

    <div v-if="gameOver" class="game-over-screen">
      <h2>Game Over</h2>
      <button class="retry-btn" @click="resetGame">Play Again</button>
    </div>

    <div class="player" :style="{ bottom: playerY + 'px' }"></div>
    <div class="obstacle" :style="{ left: obstacleX + 'px' }"></div>
  </div>
</template>

<script>
import { mapGetters, mapActions } from 'vuex';
import gameService from '../services/gameService';

import jumpSoundFile from '../assets/sounds/jump.mp3';
import scoreSoundFile from '../assets/sounds/score.mp3';
import bgMusicFile from '../assets/sounds/music.mp3';

export default {
  name: 'JumpGame',
  data() {
    return {
      gameOver: false,
      playerY: 0,
      isJumping: false,
      obstacleX: 550,
      animationFrameId: null,
      bgMusicInstance: null,
      hasSubmitted: false
    };
  },
  computed: {
    ...mapGetters(['currentScore', 'currentDifficulty'])
  },
  mounted() {
    window.addEventListener('keydown', this.handleKeyDown);
    this.gameLoop();
    this.playMusic();
  },
  beforeUnmount() {
    window.removeEventListener('keydown', this.handleKeyDown);
    cancelAnimationFrame(this.animationFrameId);
    if (this.bgMusicInstance) {
      this.bgMusicInstance.pause();
    }
  },
  methods: {
    ...mapActions(['addScore', 'changeDifficulty', 'resetStoreScore']),

    handleKeyDown(event) {
      if (event.code === 'Space') {
        this.jump();
      }
    },
    jump() {
      if (this.isJumping || this.gameOver) return;
      this.isJumping = true;
      this.playerY = 130;
      this.playSound('jump');

      setTimeout(() => {
        this.playerY = 0;
        this.isJumping = false;
      }, 450);
    },
    gameLoop() {
      if (this.gameOver) return;
      this.obstacleX -= (5 + this.currentDifficulty);

      if (this.obstacleX < -30) {
        this.obstacleX = 600; 
        this.incrementScore();
      }

      this.checkCollision();
      this.animationFrameId = requestAnimationFrame(this.gameLoop);
    },
    incrementScore() {
      if (!this.gameOver) {
        this.addScore();
        this.playSound('score');
        
        if (this.currentScore % 5 === 0) {
          const nextLevel = this.currentDifficulty + 1;
          this.changeDifficulty(nextLevel);
        }
      }
    },
    checkCollision() {
      const playerLeft = 50;
      const playerRight = 90;
      const obstacleLeft = this.obstacleX;
      const obstacleRight = this.obstacleX + 30;

      const isXOverlapping = obstacleLeft < playerRight && obstacleRight > playerLeft;
      const isYOverlapping = this.playerY < 45;

      if (isXOverlapping && isYOverlapping) {
        this.gameOver = true;
        cancelAnimationFrame(this.animationFrameId);
        
        if (this.bgMusicInstance) {
          this.bgMusicInstance.pause();
        }

        this.handleScoreSubmission();
      }
    },
    async handleScoreSubmission() {
      if (this.hasSubmitted) return;
      this.hasSubmitted = true;

      const nameInput = prompt('Game Over! Enter your name to save your score:');
      const finalName = nameInput && nameInput.trim() !== '' ? nameInput : 'Anonymous';

      try {
        await gameService.submitHighScore(finalName, this.currentScore);
        alert('Your score was saved to the server!');
      } catch (err) {
        alert('Could not reach server database.');
      }
    },
    playSound(soundName) {
      let targetFile;
      if (soundName === 'jump') targetFile = jumpSoundFile;
      if (soundName === 'score') targetFile = scoreSoundFile;

      if (targetFile) {
        const audioFX = new Audio(targetFile);
        audioFX.volume = 0.3;
        audioFX.play();
      }
    },
    playMusic() {
      this.bgMusicInstance = new Audio(bgMusicFile);
      this.bgMusicInstance.loop = true;
      this.bgMusicInstance.volume = 0.15;
      this.bgMusicInstance.play().catch(() => {});
    },
    resetGame() {
      this.resetStoreScore();
      this.changeDifficulty(1);
      this.gameOver = false;
      this.hasSubmitted = false;
      this.playerY = 0;
      this.isJumping = false;
      this.obstacleX = 550;
      
      if (this.bgMusicInstance) {
        this.bgMusicInstance.currentTime = 0;
        this.bgMusicInstance.play().catch(() => {});
      }
      this.gameLoop();
    }
  }
};
</script>

<style scoped>
.game-stage {
  position: relative;
  width: 600px;
  height: 200px;
  background-color: #f7f9fa;
  border: 3px solid #2c3e50;
  overflow: hidden;
  margin: 50px auto;
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
}
.score-display {
  position: absolute;
  top: 15px;
  left: 15px;
  font-family: sans-serif;
  font-size: 20px;
  font-weight: 700;
  color: #2c3e50;
}
.game-over-screen {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(44, 62, 80, 0.85);
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  color: #ffffff;
  font-family: sans-serif;
  z-index: 10;
}
.game-over-screen h2 {
  font-size: 28px;
  margin-bottom: 15px;
}
.retry-btn {
  padding: 10px 20px;
  font-size: 16px;
  font-weight: bold;
  color: #2c3e50;
  background-color: #2ecc71;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}
.player {
  position: absolute;
  left: 50px;
  width: 40px;
  height: 40px;
  background-color: #3498db;
  border-radius: 4px;
  transition: bottom 0.08s ease-out;
}
.obstacle {
  position: absolute;
  bottom: 0;
  width: 30px;
  height: 45px;
  background-color: #e74c3c;
  border-radius: 4px;
}
</style>
