Examples

This page contains a complete example using KayUI components.

Complete Interface

local KayUI_URL =
    "https://raw.githubusercontent.com/Kaka9191/KayUi/refs/heads/main/kayUI.lua"

local Success, Result = pcall(function()
    return loadstring(game:HttpGet(KayUI_URL))()
end)

if not Success then
    warn(Result)
    return
end

local KayUI = Result

local Window = KayUI:CreateWindow({
    Name = "My Hub",
    Theme = "Blue",
    Width = 540,
    Height = 370
})

local MainTab = Window:CreateTab("Main")
local SettingsTab = Window:CreateTab("Settings")

MainTab:AddSection("Welcome")

MainTab:AddLabel("Welcome to my interface!")

MainTab:AddButton({
    Name = "Notification",

    Callback = function()
        KayUI:Notify(
            "My Hub",
            "Everything is working!",
            3
        )
    end
})

MainTab:AddToggle({
    Name = "Example Toggle",
    Default = false,

    Callback = function(Value)
        print(Value)
    end
})

SettingsTab:AddSection("Settings")

SettingsTab:AddSlider({
    Name = "Volume",
    Min = 0,
    Max = 100,
    Default = 50
})

SettingsTab:AddDropdown({
    Name = "Mode",
    Options = {
        "Normal",
        "Advanced",
        "Custom"
    },
    Default = "Normal"
})

SettingsTab:AddKeybind({
    Name = "Shortcut",
    Default = Enum.KeyCode.F,

    Callback = function()
        print("Shortcut activated!")
    end
})

More Information

"Back to Home" (Home)

"GitHub Repository" (https://github.com/Kaka9191/KayUi)