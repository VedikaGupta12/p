<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Interactive Form Validation</title>
    <style>
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background: #f4f7f6; padding: 40px; }
        .form-container { max-width: 400px; background: white; padding: 30px; border-radius: 10px; box-shadow: 0 4px 15px rgba(0,0,0,0.1); margin: auto; }
        
        .form-group { margin-bottom: 20px; position: relative; }
        label { display: block; margin-bottom: 5px; font-weight: 600; }
        input { width: 100%; padding: 10px; border: 2px solid #ddd; border-radius: 5px; transition: border-color 0.3s; box-sizing: border-box; }
        
        /* Validation States */
        input.invalid { border-color: #e74c3c; outline: none; }
        input.valid { border-color: #2ecc71; outline: none; }
        
        .error-message { color: #e74c3c; font-size: 0.85rem; margin-top: 5px; display: none; }
        button { width: 100%; padding: 12px; background: #3498db; color: white; border: none; border-radius: 5px; cursor: pointer; font-size: 1rem; }
        button:disabled { background: #bdc3c7; cursor: not-allowed; }
    </style>
</head>
<body>

<div class="form-container">
    <h2>Sign Up</h2>
    <form id="registrationForm">
        <div class="form-group">
            <label for="username">Username</label>
            <input type="text" id="username" placeholder="At least 5 characters">
            <div class="error-message" id="userError">Username must be 5+ characters.</div>
        </div>

        <div class="form-group">
            <label for="email">Email</label>
            <input type="email" id="email" placeholder="example@domain.com">
            <div class="error-message" id="emailError">Please enter a valid email address.</div>
        </div>

        <div class="form-group">
            <label for="password">Password</label>
            <input type="password" id="password" placeholder="At least 8 characters">
            <div class="error-message" id="passError">Password must be 8+ characters.</div>
        </div>

        <button type="submit" id="submitBtn" disabled>Register</button>
    </form>
</div>

<script>
    const form = document.getElementById('registrationForm');
    const username = document.getElementById('username');
    const email = document.getElementById('email');
    const password = document.getElementById('password');
    const submitBtn = document.getElementById('submitBtn');

    // Validation Logic
    const validators = {
        username: (val) => val.length >= 5,
        email: (val) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(val),
        password: (val) => val.length >= 8
    };

    function validateInput(input, condition, errorId) {
        const errorElement = document.getElementById(errorId);
        if (condition(input.value)) {
            input.classList.add('valid');
            input.classList.remove('invalid');
            errorElement.style.display = 'none';
            return true;
        } else {
            input.classList.add('invalid');
            input.classList.remove('valid');
            errorElement.style.display = 'block';
            return false;
        }
    }

    function checkForm() {
        const isUserValid = validators.username(username.value);
        const isEmailValid = validators.email(email.value);
        const isPassValid = validators.password(password.value);
        
        // Enable button only if all are true
        submitBtn.disabled = !(isUserValid && isEmailValid && isPassValid);
    }

    // Event Listeners for Real-time feedback
    username.addEventListener('input', () => {
        validateInput(username, validators.username, 'userError');
        checkForm();
    });

    email.addEventListener('input', () => {
        validateInput(email, validators.email, 'emailError');
        checkForm();
    });

    password.addEventListener('input', () => {
        validateInput(password, validators.password, 'passError');
        checkForm();
    });

    form.addEventListener('submit', (e) => {
        e.preventDefault();
        alert('Form submitted successfully!');
    });
</script>

</body>
</html>
