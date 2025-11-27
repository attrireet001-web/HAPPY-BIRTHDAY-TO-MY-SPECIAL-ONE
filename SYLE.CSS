body {
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    margin: 0;
    font-family: 'Georgia', serif;
    background-color: #0d1a2f; /* Deep Navy Background */
    color: #f0f0f0; /* Light text color */
}

.envelope-container {
    width: 350px;
    padding: 30px;
    background-color: #2c3e50; /* Darker Slate for the 'envelope' */
    border-radius: 10px;
    box-shadow: 0 15px 30px rgba(0, 0, 0, 0.4);
    text-align: center;
    position: relative;
    overflow: hidden; 
}

/* The Secret Seal (Hiding the message) */
.secret-seal {
    width: 120px;
    height: 120px;
    line-height: 120px;
    border-radius: 50%; /* Makes it a circle */
    background-color: #ffc107; /* Gold/Yellow color */
    color: #0d1a2f;
    font-weight: bold;
    font-size: 18px;
    cursor: pointer;
    margin: 0 auto 20px auto;
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.3);
    transition: transform 0.5s ease-in-out, opacity 0.5s;
    z-index: 2; 
}

/* The Hidden Message Content */
.hidden-message {
    opacity: 0; /* Starts completely hidden */
    height: 0;
    overflow: hidden;
    transition: opacity 1s, height 1s;
}

/* CSS class added by JS when the message is opened */
.opened #seal {
    transform: scale(0.5); /* Shrink the seal */
    opacity: 0; /* Make the seal disappear */
}

.opened #message {
    opacity: 1; /* Fade the message in */
    height: auto; /* Allow the content to display */
    padding-top: 20px;
}

h2 {
    color: #ffc107;
    margin-top: 0;
}

.final-message {
    font-size: 1.3em;
    margin: 20px 0;
    color: #ffffff;
    font-style: italic;
}

.heart-line {
    margin: 15px 0;
}

.heart {
    font-size: 2em;
    animation: pulse 1.5s infinite; /* Little animated effect */
}

.signature {
    margin-top: 25px;
    font-style: normal;
    font-size: 0.9em;
    color: #aaa;
}

@keyframes pulse {
    0% { transform: scale(1); }
    50% { transform: scale(1.1); }
    100% { transform: scale(1); }
}