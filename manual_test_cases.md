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

---

# Manual Test Cases: VWO Capabilities Module (https://vwo.com/privacy-policy/?utm_medium=app&utm_source=login-page&utm_campaign=legal_privacy_login)

## Test Case 06: Verify Capabilities menu is visible in the header navigation
**Pre-conditions:** The user is on the VWO Privacy Policy page.
**Steps:**
1. Navigate to `https://vwo.com/privacy-policy/?utm_medium=app&utm_source=login-page&utm_campaign=legal_privacy_login`
2. Observe the top header navigation bar.
**Expected Result:** The "Capabilities" menu item is clearly visible and accessible in the header navigation bar alongside Pricing, Solutions, Why VWO?, Resources, and Partners.

## Test Case 07: Verify Capabilities dropdown expands on click
**Pre-conditions:** The user is on the VWO Privacy Policy page.
**Steps:**
1. Navigate to `https://vwo.com/privacy-policy/?utm_medium=app&utm_source=login-page&utm_campaign=legal_privacy_login`
2. Click on the "Capabilities" menu item in the header navigation.
**Expected Result:** A large dropdown module expands below the header, displaying a left sidebar with categories (Testing, Behavior Analytics, Voice of the Customer, Feature Experimentation, Personalization, Web Rollouts) and a content area with overview links, features, and the VWO Copilot banner.

## Test Case 08: Verify default category is selected when Capabilities dropdown opens
**Pre-conditions:** The user is on the VWO Privacy Policy page.
**Steps:**
1. Navigate to `https://vwo.com/privacy-policy/?utm_medium=app&utm_source=login-page&utm_campaign=legal_privacy_login`
2. Click on the "Capabilities" menu item.
3. Observe which category is highlighted by default in the left sidebar.
**Expected Result:** The "Testing" category is selected/highlighted by default, and its corresponding overview, sub-products, and features are displayed in the content area.

## Test Case 09: Verify sidebar category switching updates the content area
**Pre-conditions:** The Capabilities dropdown module is open.
**Steps:**
1. Click on the "Capabilities" menu item to open the dropdown.
2. Click or hover on "Behavior Analytics" in the left sidebar.
**Expected Result:** The content area updates to display the "Behavior Analytics Overview →" heading, sub-products (Web Insights, Mobile App Insights), and features list (Session Recordings, Heatmaps, Funnel Analysis, Form Analysis, Observations, +120 more).

## Test Case 10: Verify category Overview link navigates to the correct product page
**Pre-conditions:** The Capabilities dropdown module is open.
**Steps:**
1. Open the Capabilities dropdown.
2. Select "Behavior Analytics" from the left sidebar.
3. Click on the "Behavior Analytics Overview →" link in the content area.
**Expected Result:** The user is navigated to the dedicated Behavior Analytics product landing page on the VWO website.

## Test Case 11: Verify VWO Copilot banner is displayed and clickable
**Pre-conditions:** The Capabilities dropdown module is open.
**Steps:**
1. Open the Capabilities dropdown.
2. Locate the "VWO Copilot →" promotional banner in the top-right area of the dropdown.
3. Click on the VWO Copilot banner.
**Expected Result:** The VWO Copilot banner is visible with the text "Supercharge your optimization velocity with AI" and clicking it navigates the user to the VWO Copilot feature page.

## Test Case 12: Verify features list displays correctly with icons for each category
**Pre-conditions:** The Capabilities dropdown module is open.
**Steps:**
1. Open the Capabilities dropdown.
2. Select any category (e.g., "Behavior Analytics") from the left sidebar.
3. Observe the "Features" section in the content area.
**Expected Result:** A list of features is displayed with corresponding icons (e.g., Session Recordings, Heatmaps, Funnel Analysis, Form Analysis, Observations). A "+120 more" link is shown at the bottom indicating additional features are available.

## Test Case 13: Verify bottom navigation links (Platform Overview, Customer Data Platform, Program Management) are functional
**Pre-conditions:** The Capabilities dropdown module is open.
**Steps:**
1. Open the Capabilities dropdown.
2. Observe the bottom section of the dropdown module.
3. Click on "Customer Data Platform".
**Expected Result:** The bottom navigation section displays three links: "Platform Overview", "Customer Data Platform", and "Program Management". Clicking "Customer Data Platform" navigates the user to the corresponding VWO platform page.

## Test Case 14: Verify Capabilities dropdown closes when clicking outside the module
**Pre-conditions:** The Capabilities dropdown module is open.
**Steps:**
1. Open the Capabilities dropdown by clicking on "Capabilities" in the header.
2. Click on any area outside the dropdown module (e.g., the Privacy Policy page content below).
**Expected Result:** The Capabilities dropdown module closes automatically and the Privacy Policy page content is fully visible again.

## Test Case 15: Verify Capabilities module is accessible and responsive on mobile viewport
**Pre-conditions:** The user is on the VWO Privacy Policy page.
**Steps:**
1. Navigate to `https://vwo.com/privacy-policy/?utm_medium=app&utm_source=login-page&utm_campaign=legal_privacy_login`
2. Resize the browser window to a mobile viewport width (e.g., 375px).
3. Locate and interact with the navigation menu (hamburger icon or equivalent).
4. Tap on "Capabilities".
**Expected Result:** The Capabilities module adapts to a mobile-friendly layout (e.g., hamburger menu, collapsible accordion, or vertically stacked categories). All categories, features, and links remain accessible and functional.
