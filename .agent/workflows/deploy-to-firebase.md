---
description: How to deploy Mermaid Live Editor to Firebase Hosting
---

# Deploy to Firebase Hosting

1.  **Build the project**
    Generate the static files in the `docs` directory.

    ```bash
    pnpm build
    ```

2.  **Login to Firebase (if not already)**

    ```bash
    firebase login
    ```

3.  **Initialize Firebase (if not already)**
    If you haven't set up the project alias yet:

    ```bash
    firebase use --add
    ```

4.  **Deploy**
    ```bash
    firebase deploy --only hosting
    ```
