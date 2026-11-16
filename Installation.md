Installation

This page explains how to load KayUI into your Lua project.

Loading the Library

KayUI can be loaded directly from its GitHub repository.

local KayUI_URL =
    "https://raw.githubusercontent.com/Kaka9191/KayUi/refs/heads/main/kayUI.lua"

local Success, Result = pcall(function()
    return loadstring(game:HttpGet(KayUI_URL))()
end)

if not Success then
    warn("Failed to load KayUI:", Result)
    return
end

local KayUI = Result

Important

- An internet connection is required to retrieve the library.
- The execution environment must support the required Lua APIs.
- "loadstring" and "game:HttpGet" availability depends on the environment.

Next Step

After loading the library, you can create your first window.

"Creating a Window" (Create-Window)

"Back to Home" (Home)