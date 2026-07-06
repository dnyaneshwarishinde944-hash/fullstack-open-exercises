
```mermaid id="spa-note-create"
sequenceDiagram
    participant browser
    participant server

    Note right of browser: User writes a note and clicks Save

    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa
    activate server
    server-->>browser: 201 Created (note saved as JSON)
    deactivate server

    Note right of browser: Browser adds new note to local state (no page reload)

    Note right of browser: UI re-renders updated notes list instantly
```


