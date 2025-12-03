# NZ WHV Automation

<h1 align="center">NZ WHV Automation</h1>

<p align="center">
  A userscript to automate the New Zealand Working Holiday Visa (WHV) application process. It handles form filling, page navigation, and error management, aiming to improve the chances of a successful application during high-traffic openings.
</p>

<p align="center">
  <img src="../images/GUI.png" alt="GUI" width="25%" style="box-shadow: 0 0 20px rgba(0,0,0,0.15); border-radius: 10px;">
</p>

## Table of Contents
- [Configuration Reference](#configuration-reference)
- [Features Overview](#features-overview)
- [Disclaimer](#disclaimer)

## Configuration Reference

The script automatically saves your configuration to the browser's LocalStorage. You can modify the following settings directly via the GUI:

```json
{
  "settings": {
    "autoNext": true,
    "autoSubmit": true,
    "targetCountry": "Japan"
  }
}
```

- **Auto Next**: Automatically clicks the "Next" button after filling a page.
- **Auto Submit**: Automatically clicks the final "Submit" button (use with caution).
- **Target Country**: Select the specific Working Holiday scheme you are applying for (e.g., Japan, China).

## Features Overview
- **Multi-Country Support**: Supports configuration for different Working Holiday schemes (e.g., Japan, China), automatically identifying CountryId.
- **Automated Form Filling**:
  - **Personal Info**: Precisely matches ASP.NET control IDs (e.g., `address1TextBox`), supporting complex address and contact filling.
  - **Medical & Character**: Automatically handles all "No" options and intelligently handles special cases (e.g., TB Risk).
  - **WHS Specific**: Automatically fills key fields like intended travel date and proof of funds.
- **Smart Navigation & Validation**:
  - **Forced Validation**: After filling the WHS page, automatically jumps to the Character tab and back to force a server-side Session state update, preventing submission failures.
  - **Async Delayed Filling**: Uses a 200ms interval async filling strategy to mimic human operation, effectively bypassing server Rate Limiting.
- **Rate Limit Protection**:
  - Intelligently identifies "Please try again later" and "Site busy" errors.
  - Built-in exponential backoff algorithm to automatically pause and retry when the server is busy.
- **Auto Captcha Detection**: Identifies Google reCAPTCHA on `Submit.aspx`, automatically pauses the script, and prompts the user to complete verification manually.
- **High Load Auto-Refresh**: Automatically refreshes when a "Site is under high load" page is detected to preempt connection slots.
- **Real-time GUI Control Panel**: Provides a visual interface to modify configuration in real-time without refreshing the page.
- **Auto Login**: Supports automatic maintenance of `ASP.NET_SessionId` and `ImmigrationAuth` Cookies.

## Technical Details

This script is developed based on deep analysis of the Immigration New Zealand website, specifically optimized for the ASP.NET Web Forms architecture:

1.  **ViewState & EventValidation Management**:
    - Core Mechanism: Automatically extracts and maintains `__VIEWSTATE` and `__EVENTVALIDATION` hidden fields.
    - Fault Tolerance: Ensures every POST request carries the latest hash from the previous response, completely resolving "Invalid Viewstate" or "MAC validation failed" exceptions.

2.  **Smart Dynamic Control ID Matching**:
    - For ASP.NET dynamically generated long IDs (e.g., `_ctl0:ContentPlaceHolder1:personDetails:familyNameTextBox`), the script abandons hardcoded full IDs.
    - Adopts **Suffix Matching** and **Regex Matching** strategies to precisely locate input boxes regardless of how the server changes `_ctl` prefixes or container IDs.

3.  **Wizard Session Maintenance**:
    - Strictly parses the `rqs` (Request Query String) parameter in the URL. This is the key token for the server to maintain wizard steps.
    - In the standard `GET -> POST -> 302 Redirect` flow, the script automatically captures the new `rqs` from the redirect URL to ensure the session is not interrupted, avoiding "Session Expired" errors.

4.  **Data Format & Protocol Compliance**:
    - **Date Format**: Enforces the `d MMMM, yyyy` format required by the backend interface (e.g., `13 December, 2001`), bypassing potential format inconsistencies in the frontend jQuery UI Datepicker.
    - **Hidden Fields**: Automatically fills auxiliary fields like `ClientScrollHeight` to perfectly simulate a real browser submission payload.

5.  **Advanced Anti-Bot Evasion**:
    - **Full Event Chain Simulation**: When filling fields, sequentially triggers `focus`, `input`, `change`, `blur` events to ensure frontend validation logic like `nzis.UpdateTextBoxErrorLabel` is triggered.
    - **Async Human-like Operation**: Uses `async/await` to implement non-blocking delay queues, combined with random Jitter, making the operation trajectory look more like a real user in server logs rather than a high-frequency script.

6.  **Exception Handling & Resilience Engineering**:
    - **Exponential Backoff**: When encountering `503 Service Unavailable` or "Please try again later" errors, the script does not blindly retry but uses exponentially increasing wait times (1s, 2s, 4s...) to minimize server pressure and increase recovery success rates.
    - **State Self-Healing**: Built-in State Machine identifies incomplete page loads or DOM rendering delays and automatically triggers partial refreshes or refills without human intervention.

7.  **Architecture & Performance Optimization**:
    - **Headless Browser Friendly**: Code structure decouples DOM manipulation from business logic, theoretically portable to headless browser environments like Puppeteer/Playwright.
    - **Zero External Dependencies**: The script does not depend on jQuery (although the site uses it) or other heavy libraries. All DOM operations are implemented using native JavaScript APIs (`querySelector`, `dispatchEvent`), resulting in extremely high execution efficiency and low memory usage.

8.  **Data Privacy & Security**:
    - **Local Storage**: All sensitive data (passport numbers, addresses, etc.) is stored only in the user's browser `localStorage` and is **never uploaded** to any third-party server.
    - **Code Transparency**: The script is fully open source and unobfuscated, allowing users to audit code logic at any time to ensure no backdoors or malicious behavior.

9.  **Domain Logic Mapping**:
    - **Precise Mapping**: Built-in latest industry code library from Immigration New Zealand (e.g., `L783300` corresponds to Computer Maintenance), automatically handling the complex "Search -> Select" interaction logic in `Personal3.aspx`, avoiding submission failures due to manual typo errors.
    - **Fuzzy Occupation Matching**: For the occupation search box, the script supports fuzzy keyword input and automatically selects the best match, restoring real user search behavior.

10. **Seamless Payment Gateway Handoff**:
    - **Payment Page Detection**: The script intelligently identifies the `OnlinePayment.aspx` page and automatically stops the automation flow at this point, smoothly handing control over to the user for sensitive payment operations to ensure fund security.
    - **Session Pre-warming**: Before entering the payment page, the script ensures all prerequisite Session states have been correctly submitted to prevent "Payment Successful but Application Failed" tragedies due to lost Sessions.

11. **Runtime Persistence**:
    - **Cross-Page State Sync**: Uses `localStorage` to store runtime states (such as the `whsValidated` flag), allowing the script to accurately resume from the last execution step even after a browser crash or manual refresh, without starting over.
    - **Config Hot Reload**: Supports dynamic configuration modification (such as switching target countries) while the script is running, responding immediately to changes without restarting the browser.

## Disclaimer
This project is for educational and research purposes only. Use at your own risk. Automated operations may result in account bans or application failures. The author is not responsible for any consequences resulting from the use of this tool.
