# Manual Test Cases: VWO Login (https://app.vwo.com/#/login)

## Test Case 01: Successful login with valid credentials
**Pre-conditions:** The user has valid VWO login credentials.
**Steps:**
1. Navigate to `https://app.vwo.com/#/login`
2. Enter the valid email address in the Username field.
3. Enter the corresponding valid password in the Password field.
4. Click the "Sign In" button.
**Expected Result:** The user is successfully authenticated and redirected to the VWO dashboard.

## Test Case 02: Login failure with invalid password
**Pre-conditions:** The user has a registered email but an incorrect password.
**Steps:**
1. Navigate to `https://app.vwo.com/#/login`
2. Enter a registered email address.
3. Enter an incorrect password.
4. Click the "Sign In" button.
**Expected Result:** Login fails. An error message "Your email, password, IP address or location did not match" is displayed to the user.

## Test Case 03: Login failure with unregistered email
**Pre-conditions:** The user does not have an account.
**Steps:**
1. Navigate to `https://app.vwo.com/#/login`
2. Enter an unregistered, random email address.
3. Enter any password.
4. Click the "Sign In" button.
**Expected Result:** Login fails. An error message indicating invalid credentials is displayed.

## Test Case 04: Validation error with invalid email format
**Pre-conditions:** None.
**Steps:**
1. Navigate to `https://app.vwo.com/#/login`
2. Enter an email address string without an `@` symbol (e.g., "invalid_email_format").
3. Enter any password.
4. Click the "Sign In" button.
**Expected Result:** A validation error "Please enter a valid email address." appears under the email field.

## Test Case 05: Validation error for empty credentials
**Pre-conditions:** None.
**Steps:**
1. Navigate to `https://app.vwo.com/#/login`
2. Leave the email and password fields totally empty.
3. Click the "Sign In" button.
**Expected Result:** Validation errors appear indicating that the email and password fields cannot be left blank.
