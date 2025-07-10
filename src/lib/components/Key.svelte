<script>
    import { onMount } from 'svelte';
    
    let inputValue = $state('');
    let pressedKey = $state('');
    let uppercase = $state(false);
    
    // Keyboard layout definition
    const rows = [
        ['`', '1', '2', '3', '4', '5', '6', '7', '8', '9', '0', '-', '=', 'Backspace'],
        ['Tab', 'q', 'w', 'e', 'r', 't', 'y', 'u', 'i', 'o', 'p', '[', ']', '\\'],
        ['Caps', 'a', 's', 'd', 'f', 'g', 'h', 'j', 'k', 'l', ';', '\'', 'Enter'],
        ['Shift', 'z', 'x', 'c', 'v', 'b', 'n', 'm', ',', '.', '/', 'Shift'],
        ['Space']
    ];
    
    // Key size configuration
    const keySizes = {
        'Backspace': 'wide',
        'Tab': 'medium',
        '\\': 'medium',
        'Caps': 'medium',
        'Enter': 'wide',
        'Shift': 'extra-wide',
        'Space': 'ultra-wide'
    };
    
    // Handle virtual key press
    function handleKeyPress(key) {
        pressedKey = key;
        
        setTimeout(() => {
            pressedKey = '';
        }, 150);
        
        if (key === 'Backspace') {
            inputValue = inputValue.slice(0, -1);
        } else if (key === 'Space') {
            inputValue += ' ';
        } else if (key === 'Shift') {
            uppercase = !uppercase;
        } else if (key.length === 1) {
            inputValue += uppercase ? key.toUpperCase() : key;
        }
    }
    
    // Handle physical keyboard events
    function handlePhysicalKey(event) {
        if (event.ctrlKey || event.altKey || event.metaKey) return;
        
        const key = event.key;
        pressedKey = key;
        
        setTimeout(() => {
            pressedKey = '';
        }, 150);
        
        if (key === 'Shift') {
            uppercase = true;
        }
    }
    
    function handleKeyUp(event) {
        if (event.key === 'Shift') {
            uppercase = false;
        }
    }
    
    // Set up physical keyboard listeners
    $effect(() => {
        window.addEventListener('keydown', handlePhysicalKey);
        window.addEventListener('keyup', handleKeyUp);
        
        return () => {
            window.removeEventListener('keydown', handlePhysicalKey);
            window.removeEventListener('keyup', handleKeyUp);
        };
    });
</script>

<div class="keyboard-container">
    <!-- Input Box -->
    <input
        type="text"
        bind:value={inputValue}
        placeholder="Type something..."
        class="input-box"
        autocomplete="off"
    />
    
    <!-- Virtual Keyboard -->
    <div class="keyboard">
        {#each rows as row, i}
            <div class="row">
                {#each row as key}
                    <button
                        class="key"
                        class:wide={keySizes[key] === 'wide'}
                        class:medium={keySizes[key] === 'medium'}
                        class:extra-wide={keySizes[key] === 'extra-wide'}
                        class:ultra-wide={keySizes[key] === 'ultra-wide'}
                        class:active={pressedKey === key || 
                            (key === 'Shift' && uppercase) ||
                            (key.length === 1 && pressedKey.toLowerCase() === key.toLowerCase())}
                        onclick={() => handleKeyPress(key)}
                        aria-label={key === 'Space' ? 'Space' : key}
                    >
                        {#if key === 'Space'}
                            &nbsp;
                        {:else if key === 'Shift'}
                            {uppercase ? '⇧' : 'Shift'}
                        {:else}
                            {uppercase && key.length === 1 ? key.toUpperCase() : key}
                        {/if}
                    </button>
                {/each}
            </div>
        {/each}
    </div>
</div>

<style>
    .keyboard-container {
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 2rem;
        padding: 2rem;
        max-width: 900px;
        margin: 0 auto;
    }
    
    .input-box {
        width: 100%;
        padding: 1rem;
        font-size: 1.2rem;
        border: 2px solid #3498db;
        border-radius: 8px;
        outline: none;
        transition: border-color 0.3s;
    }
    
    .input-box:focus {
        border-color: #e74c3c;
        box-shadow: 0 0 5px rgba(231, 76, 60, 0.5);
    }
    
    .keyboard {
        background: #2c3e50;
        border-radius: 10px;
        padding: 1rem;
        box-shadow: 0 10px 20px rgba(0, 0, 0, 0.3);
    }
    
    .row {
        display: flex;
        justify-content: center;
        gap: 0.5rem;
        margin-bottom: 0.5rem;
    }
    
    .key {
        height: 60px;
        min-width: 60px;
        background: #34495e;
        color: #ecf0f1;
        border: none;
        border-radius: 5px;
        font-size: 1rem;
        display: flex;
        align-items: center;
        justify-content: center;
        cursor: pointer;
        transition: all 0.1s ease;
        box-shadow: 0 4px 0 #2c3e50;
        user-select: none;
    }
    
    .key:hover {
        background: #3d566e;
    }
    
    .key.active {
        transform: translateY(4px);
        box-shadow: 0 0 0 #2c3e50;
        background: #e74c3c;
    }
    
    .wide { width: 90px; }
    .medium { width: 75px; }
    .extra-wide { width: 110px; }
    .ultra-wide { width: 400px; }
    
    /* Special styling for Shift key when active */
    .key.active[data-key="Shift"] {
        background: #27ae60;
    }
</style>