<div class="keyboard-container p-6 bg-gray-800 rounded-lg shadow-xl mx-auto">
  <!-- Row 1: Number Keys and Special Characters -->
  <div class="keyboard-row flex justify-center ">
    <button class="key text-gray-100">1</button>
    <button class="key text-gray-100">2</button>
    <button class="key text-gray-100">3</button>
    <button class="key text-gray-100">4</button>
    <button class="key text-gray-100">5</button>
    <button class="key text-gray-100">6</button>
    <button class="key text-gray-100">7</button>
    <button class="key text-gray-100">8</button>
    <button class="key text-gray-100">9</button>
    <button class="key text-gray-100">0</button>
    <button class="key text-gray-100">-</button>
    <button class="key text-gray-100">+</button>
  </div>

  <!-- Row 2: Letters A-Z -->
  <div class="keyboard-row flex justify-center ">
    <button class="key text-gray-100">Q</button>
    <button class="key text-gray-100">W</button>
    <button class="key text-gray-100">E</button>
    <button class="key text-gray-100">R</button>
    <button class="key text-gray-100">T</button>
    <button class="key text-gray-100">Y</button>
    <button class="key text-gray-100">U</button>
    <button class="key text-gray-100">I</button>
    <button class="key text-gray-100">O</button>
    <button class="key text-gray-100">P</button>
  </div>

  <!-- Row 3: Letters A-Z -->
  <div class="keyboard-row flex justify-center ">
    <button class="key text-gray-100">A</button>
    <button class="key text-gray-100">S</button>
    <button class="key text-gray-100">D</button>
    <button class="key text-gray-100">F</button>
    <button class="key text-gray-100">G</button>
    <button class="key text-gray-100">H</button>
    <button class="key text-gray-100">J</button>
    <button class="key text-gray-100">K</button>
    <button class="key text-gray-100">L</button>
  </div>

  <!-- Row 4: Letters and Enter/Shift -->
  <div class="keyboard-row flex justify-center">
    <button class="key text-gray-100">Z</button>
    <button class="key text-gray-100">X</button>
    <button class="key text-gray-100">C</button>
    <button class="key text-gray-100">V</button>
    <button class="key text-gray-100">B</button>
    <button class="key text-gray-100">N</button>
    <button class="key text-gray-100">M</button>
    <button class="key text-gray-100">,</button>
    <button class="key text-gray-100">.</button>
    <button class="key text-gray-100">/</button>
  </div>

  <!-- Row 5: Space Bar and Miscellaneous -->
  <div class="keyboard-row flex justify-center">
    <button class="key spacebar text-gray-100">Space</button>
    <button class="key text-gray-100">Shift</button>
    <button class="key text-gray-100">Enter</button>
  </div>
</div>


<style>
    /* Basic styling for the keys */
.key {
  padding: 10px 16px;
  margin: 4px;
  background-color: #2d3748; /* Darker background for keys */
  border: 1px solid #4a5568; /* Subtle border to make keys appear separated */
  border-radius: 6px;
  font-size: 1.2rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s ease-in-out;
}

.key:hover {
  background-color: #4a5568;
}

/* Spacebar and other larger keys */
.spacebar {
  width: 240px; /* Spacebar is larger */
  background-color: #4a5568;
  text-align: center;
  border-radius: 8px;
}

/* Keyboard Row */
.keyboard-row {
  display: flex;
  justify-content: center;
  margin-bottom: 10px;
}

/* Keyboard Container */
.keyboard-container {
  background-color: #1a202c; /* Dark background for the keyboard */
  border-radius: 12px;
  padding: 20px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.2);
  max-width: 600px;
  margin: 0 auto;
}

</style>