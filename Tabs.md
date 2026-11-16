Tabs

Tabs organize your interface into separate sections.

Creating a Tab

local MainTab = Window:CreateTab("Main")

Multiple Tabs

local MainTab = Window:CreateTab("Main")
local SettingsTab = Window:CreateTab("Settings")
local AboutTab = Window:CreateTab("About")

Each tab can contain its own components.

Adding Components

MainTab:AddLabel("Welcome to KayUI!")

MainTab:AddButton({
    Name = "Click Me",
    Callback = function()
        print("Hello!")
    end
})

Next Step

"Components" (Components)

"Back to Home" (Home)