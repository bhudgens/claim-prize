# Prize Claim Page

A static HTML page for claiming prizes using JWT tokens from the Carter Network Challenges prize server.

## Features

- **JWT Validation**: Securely validates JWT tokens signed with RS256
- **Prize Display**: Shows the prize amount from the validated token
- **Shareable Links**: Updates the URL with the token for easy sharing
- **Modern UI**: Bootstrap-based responsive design with animations
- **Error Handling**: Clean error messages for invalid tokens

## Setup

1. Clone this repository
2. Host the `index.html` file on a web server or GitHub Pages
3. Ensure the prize server is running and issuing JWT tokens

## Usage

1. Obtain a JWT token from the prize server by completing network challenges
2. Paste the token into the input field
3. Click "Validate Token"
4. If valid, the page will display congratulations and the prize amount
5. Share the updated URL to show others your prize

## Technical Details

- Uses the `jose` library for JWT verification
- Validates tokens against a hardcoded RSA public key
- Requires the JWT payload to contain a `prizeValue` field with a numeric value
- Tokens must be signed with RS256 algorithm

## GitHub Pages

This repository is configured for GitHub Pages deployment. The main page is `index.html` in the root directory.