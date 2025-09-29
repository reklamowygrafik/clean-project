# VS Code Workspace Configuration

## Ten plik definiuje konfigurację workspace dla projektu [NAZWA_PROJEKTU]

{
    "folders": [
        {
            "path": "."
        }
    ],
    "settings": {
        "editor.tabSize": 4,
        "editor.insertSpaces": true,
        "editor.detectIndentation": false,
        "files.encoding": "utf8",
        "files.eol": "\n",
        "editor.rulers": [80, 120],
        "files.exclude": {
            "**/node_modules": true,
            "**/vendor": true,
            "**/.git": true,
            "**/.DS_Store": true,
            "**/Thumbs.db": true
        },
        "search.exclude": {
            "**/node_modules": true,
            "**/vendor": true,
            "**/.git": true
        }
    },
    "extensions": {
        "recommendations": [
            "ms-vscode.vscode-json",
            "bradlc.vscode-tailwindcss",
            "ms-vscode.sublime-keybindings",
            "github.copilot"
        ]
    }
}
