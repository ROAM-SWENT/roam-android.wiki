## Project Risks & Feasibility Assessment

### 1. APIs and External Services (Gemini, Firebase, Maps)
*   **Burning Through Our API Budget:** Since we are calling Gemini directly through Firebase, our project budget is definitely not unlimited. A runaway bug on the Android side (like an infinite loop) or sending uncompressed, heavy images could drain our funds overnight.
    *   *How we'll handle it:* We will set up strict hard caps and billing alerts in the Google Cloud/Firebase console. If the app hits our max budget, the service will simply cut off. We’ll aggressively compress images on the device to keep token costs as low as possible. Crucially, we will also enable Firebase App Check to ensure only our actual Android app can trigger the API, preventing bots or scripts from spamming our endpoint and draining our budget.
    *   *Feasibility:* High. Firebase and Google Cloud provide built-in tools for billing alerts and App Check.
*   **AI Hallucinations:** Gemini is great, but it might confidently misidentify a monument or invent historical facts.
    *   *How we'll handle it:* We'll feed the phone's GPS coordinates into the prompt alongside the photo to give the AI better context (e.g., "What is this building at these coordinates?"). We'll also add a clear UI disclaimer that the guide is AI-generated.
    *   *Feasibility:* High. The API easily handles multimodal inputs (text + image + location). It just requires a bit of prompt engineering on our end, with no extra cost.
*   **API Latency & UI Freezes:** Taking a photo, waiting for the upload, and fetching the AI text takes time. If not handled well, the app will feel broken.
    *   *How we'll handle it:* We need proper asynchronous calls and loading states.
   *   *Feasibility:* High. We obviously can't eliminate the actual latency since we have to wait for the network and the AI to do their thing. However, integrating a loading screen or an animation to let the user know the app is working and hasn't frozen is straightforward. Building these UI loading states is a standard part of Android development and very easy for the team to implement.

### 2. Android Technical Challenges

*   **Poor Network at Tourist Sites:** Users will probably be in thick stone buildings or remote areas with bad reception. If the app needs the internet to do *anything*, it'll feel completely broken offline.
    *   *How we'll handle it:* We'll implement a "read-only" offline mode. If there's no internet, users can still open the app, look at their past photos, and read the guides we've already saved to the local database. However, if they try to snap a *new* photo for the AI to analyze, we'll just show a clean "No connection" error instead of trying to build a complicated background syncing system.
    *   *Feasibility:* High. Fetching saved data from a local database is a standard Android feature and very doable for our timeframe, as it avoids the massive headache of background synchronization.
*   **Urban GPS Bouncing:** In places like Paris, the GPS can be off by several streets due to tall buildings.
    *   *How we'll handle it:* We can't fix the hardware, but we can treat the location as a general "search radius" for Gemini rather than an exact pinpoint. 
    *   *Feasibility:* High. This is just a practical workaround that costs nothing and requires minimal code changes.
*   **Permission Denials:** If users block camera or location access, the core app is useless.
    *   *How we'll handle it:* We'll build educational screens explaining *why* we need the permissions before triggering the actual OS popup.
    *   *Feasibility:* High. The Android SDK provides all the necessary tools for this, and it’s a standard mobile development pattern we can easily implement.

### 3. Security & Data Privacy

*   **Leaking API Keys:** Pushing our `google-services.json` or Gemini keys to a public GitHub repo is a classic student mistake that can lead to hijacked quotas.
    *   *How we'll handle it:* We'll strictly use `local.properties` and configure our `.gitignore` properly before the very first commit.
    *   *Feasibility:* Very High. It just requires basic Git discipline on day one.
*   **Firebase Security Rules:** Leaving the database in "Test Mode" means anyone could delete or access our users' data.
    *   *How we'll handle it:* We'll integrate Firebase Auth (Anonymous or Google Sign-in) and lock down the database rules so users only access their own data.
    *   *Feasibility:* Moderate. The tools are free and perfectly suited for the app, but understanding Firebase's specific security rule syntax can be tricky.
*   **Privacy Concerns (GDPR):** Storing photos and precise GPS trails is sensitive.
    *   *How we'll handle it:* We'll only collect what's strictly necessary, add a basic privacy policy, and include a "Delete my account and data" button.
    *   *Feasibility:* High. Firebase provides simple built-in methods (`user.delete()`) to handle account deletion cleanly.

### 4. Team & Organization

*   **Scope Creep:** It's tempting to build out the audio guides, maps, and social sharing right away.
    *   *How we'll handle it:* We'll stick to a strict MVP. The audio guide and map views go straight to the enhancement backlog until the core camera-to-AI loop works perfectly.
    *   *Feasibility:* High. This just relies on the Scrum Master and Product Owner strictly enforcing the sprint goals.