sequenceDiagram
participant browser
participant server

    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa (new note data)
    server-->>browser: {"message":"note created"}

    Note right of browser: The browser execute the onSubmit callback function that appends the new li to the notes list and call the function that rerenders the notes
