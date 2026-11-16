Components

KayUI provides several components for building interactive interfaces.

AddSection

Creates a section title.

MainTab:AddSection("General")

AddLabel

Displays informational text.

MainTab:AddLabel("Welcome!")

AddButton

Creates a clickable button.

MainTab:AddButton({
    Name = "Execute",
    Callback = function()
        print("Button clicked!")
    end
})

AddToggle

Creates an on/off switch.

MainTab:AddToggle({
    Name = "Enable Feature",
    Default = false,

    Callback = function(Value)
        print("Enabled:", Value)
    end
})

AddSlider

Creates a numeric slider.

MainTab:AddSlider({
    Name = "Volume",
    Min = 0,
    Max = 100,
    Default = 50,

    Callback = function(Value)
        print("Volume:", Value)
    end
})

AddDropdown

Creates a selectable list.

MainTab:AddDropdown({
    Name = "Select Option",

    Options = {
        "Option 1",
        "Option 2",
        "Option 3"
    },

    Default = "Option 1",

    Callback = function(Value)
        print("Selected:", Value)
    end
})

AddKeybind

Creates a keyboard shortcut.

MainTab:AddKeybind({
    Name = "Shortcut",
    Default = Enum.KeyCode.F,

    Callback = function()
        print("Key pressed!")
    end
})

Component Methods

Some components return objects that expose additional methods.

Component| Methods
Toggle| Set, Get
Slider| Set, Get
Dropdown| Set, Get
Keybind| Set, Get, Destroy

See the individual examples above for usage.

Next Step

"Notifications" (Notifications)

"Back to Home" (Home)