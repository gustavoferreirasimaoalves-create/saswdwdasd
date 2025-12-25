

local COOLDOWN_SECONDS = 4
task.wait(COOLDOWN_SECONDS)

local Players = game:GetService('Players')
local Replicated = game:GetService('ReplicatedStorage')
local Workspace = game:GetService('Workspace')
local LocalPlayer = Players.LocalPlayer

if not LocalPlayer then
    LocalPlayer = Players.PlayerAdded:Wait()
end
local playerGui = LocalPlayer:FindFirstChild('PlayerGui') or game.CoreGui

-- == Remote Finder ==
local function findRemote()
    local ok, result = pcall(function()
        if
            Replicated:FindFirstChild('Packages')
            and Replicated.Packages:FindFirstChild('Net')
        then
            local Net = Replicated.Packages.Net
            if type(Net) == 'table' then
                return Net['RE/AdminPanelService/ExecuteCommand']
            else
                local exec = Net:FindFirstChild(
                    'RE/AdminPanelService/ExecuteCommand'
                ) or Net:FindFirstChild('ExecuteCommand')
                return exec
            end
        end
    end)
    if ok and result then
        return result
    end

    local function search(parent, depth)
        if depth <= 0 then
            return nil
        end
        for _, v in ipairs(parent:GetChildren()) do
            if v.Name == 'ExecuteCommand' then
                return v
            end
            local found = search(v, depth - 1)
            if found then
                return found
            end
        end
        return nil
    end

    local deadline = tick() + 6
    while tick() < deadline do
        local found = search(Replicated, 4)
        if found then
            return found
        end
        task.wait(0.2)
    end
    return nil
end

local Remote = findRemote()

-- == Configs ==
local AllCommands = {
    'ragdoll',
    'rocket',
    'balloon',
    'nightvision',
    'jumpscare',
    'inverse',
    'tiny',
    'morph',
}
local SelectedCommands = {}
for _, v in ipairs(AllCommands) do
    SelectedCommands[v:lower()] = true
end
local ESP_ENABLED = false
local XRAY_ENABLED = false

-- == GUI ==
local gui = Instance.new('ScreenGui')
gui.ResetOnSpawn = false
gui.Name = 'BersksSpamHub'
gui.Parent = playerGui

-- Main window
local main = Instance.new('Frame', gui)
main.Size = UDim2.new(0, 260, 0, 340)
main.Position = UDim2.new(1, -275, 0.4, -150)
main.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
main.BorderSizePixel = 0
main.Active = true
main.Draggable = true
main.ClipsDescendants = true
Instance.new('UICorner', main).CornerRadius = UDim.new(0, 10)

-- Top Bar (main)
local top = Instance.new('Frame', main)
top.Size = UDim2.new(1, 0, 0, 45)
top.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
top.BorderSizePixel = 0
Instance.new('UICorner', top).CornerRadius = UDim.new(0, 10)

local title = Instance.new('TextLabel', top)
title.Size = UDim2.new(1, -80, 1, 0)
title.Position = UDim2.new(0, 10, 0, 0)
title.Text = 'Bersks Spam'
title.Font = Enum.Font.GothamBold
title.TextSize = 24
title.TextColor3 = Color3.fromRGB(255, 255, 255)
title.BackgroundTransparency = 1
title.TextXAlignment = Enum.TextXAlignment.Left

local minimize = Instance.new('TextButton', top)
minimize.Size = UDim2.new(0, 35, 0, 35)
minimize.Position = UDim2.new(1, -40, 0, 5)
minimize.Text = '–'
minimize.Font = Enum.Font.GothamBold
minimize.TextSize = 28
minimize.TextColor3 = Color3.fromRGB(255, 255, 255)
minimize.BackgroundTransparency = 1

-- == ENGENHARIA (ENGRENAGEM) CORRIGIDA ==
local settingsBtn = Instance.new('ImageButton', top)
settingsBtn.Size = UDim2.new(0, 32, 0, 32)
settingsBtn.Position = UDim2.new(1, -75, 0, 6)
settingsBtn.BackgroundTransparency = 1
settingsBtn.Image = 'rbxassetid://3926305904'
settingsBtn.ImageRectOffset = Vector2.new(4, 804)
settingsBtn.ImageRectSize = Vector2.new(36, 36)
settingsBtn.ImageColor3 = Color3.new(1, 1, 1)
settingsBtn.ScaleType = Enum.ScaleType.Fit
settingsBtn.ZIndex = 2

-- Lista de jogadores (main)
local scroll = Instance.new('ScrollingFrame', main)
scroll.Size = UDim2.new(1, 0, 1, -50)
scroll.Position = UDim2.new(0, 0, 0, 50)
scroll.CanvasSize = UDim2.new(0, 0, 0, 0)
scroll.ScrollBarThickness = 6
scroll.BackgroundTransparency = 1
scroll.BorderSizePixel = 0

-- HUB SETTINGS (com Scroll interno para todas as opções)
local settings = Instance.new('Frame', gui)
settings.Visible = false
settings.Size = UDim2.new(0, 260, 0, 340)
settings.Position = main.Position
settings.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
settings.BorderSizePixel = 0
settings.Active = true
settings.Draggable = true
Instance.new('UICorner', settings).CornerRadius = UDim.new(0, 10)

-- Top bar (settings) com botão de voltar sempre visível
local settop = Instance.new('Frame', settings)
settop.Size = UDim2.new(1, 0, 0, 45)
settop.BackgroundColor3 = Color3.fromRGB(45, 45, 45)
settop.BorderSizePixel = 0
Instance.new('UICorner', settop).CornerRadius = UDim.new(0, 10)

local backBtn = Instance.new('TextButton', settop)
backBtn.Size = UDim2.new(0, 40, 0, 30)
backBtn.Position = UDim2.new(0, 8, 0, 7)
backBtn.Text = '<'
backBtn.Font = Enum.Font.GothamBold
backBtn.TextSize = 20
backBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
backBtn.BackgroundTransparency = 0
backBtn.BackgroundColor3 = Color3.fromRGB(38, 38, 38)
Instance.new('UICorner', backBtn).CornerRadius = UDim.new(0, 6)

local settit = Instance.new('TextLabel', settop)
settit.Size = UDim2.new(1, -60, 1, 0)
settit.Position = UDim2.new(0, 56, 0, 0)
settit.Text = 'BERSKS HUB'
settit.Font = Enum.Font.GothamBold
settit.TextSize = 23
settit.TextColor3 = Color3.fromRGB(255, 255, 255)
settit.BackgroundTransparency = 1
settit.TextXAlignment = Enum.TextXAlignment.Left

-- Scroll interno para conter poderes + toggles
local settingsScroll = Instance.new('ScrollingFrame', settings)
settingsScroll.Size = UDim2.new(1, -16, 1, -60) -- deixa margem para top e bordas
settingsScroll.Position = UDim2.new(0, 8, 0, 52)
settingsScroll.CanvasSize = UDim2.new(0, 0, 0, 0)
settingsScroll.ScrollBarThickness = 6
settingsScroll.BackgroundTransparency = 1
settingsScroll.BorderSizePixel = 0
settingsScroll.AutomaticCanvasSize = Enum.AutomaticSize.Y -- permitir ajustar dependendo do conteúdo

-- Powers label placed inside scroll
local powersLabel = Instance.new('TextLabel', settingsScroll)
powersLabel.Size = UDim2.new(1, 0, 0, 24)
powersLabel.Position = UDim2.new(0, 0, 0, 6)
powersLabel.Text = 'Ativar poderes:'
powersLabel.Font = Enum.Font.GothamSemibold
powersLabel.TextSize = 19
powersLabel.TextColor3 = Color3.fromRGB(210, 235, 255)
powersLabel.BackgroundTransparency = 1
powersLabel.TextXAlignment = Enum.TextXAlignment.Left

-- Checkboxes (colocados dentro do settingsScroll)
local yPos = 36 -- inicia abaixo do powersLabel
for _, cmd in ipairs(AllCommands) do
    local cb = Instance.new('TextButton', settingsScroll)
    cb.Size = UDim2.new(1, -30, 0, 24)
    cb.Position = UDim2.new(0, 14, 0, yPos)
    cb.BackgroundColor3 = Color3.fromRGB(42, 46, 60)
    cb.BorderSizePixel = 0
    cb.Font = Enum.Font.GothamBold
    cb.TextColor3 = Color3.fromRGB(255, 255, 255)
    cb.TextXAlignment = Enum.TextXAlignment.Left
    cb.Text = (SelectedCommands[cmd:lower()] and '✅ ' or '❌ ')
        .. cmd:upper()
    cb.TextSize = 18
    Instance.new('UICorner', cb).CornerRadius = UDim.new(0, 7)
    cb.MouseButton1Click:Connect(function()
        SelectedCommands[cmd:lower()] = not SelectedCommands[cmd:lower()]
        cb.Text = (SelectedCommands[cmd:lower()] and '✅ ' or '❌ ')
            .. cmd:upper()
    end)
    yPos = yPos + 34
end

-- ESP e XRAY inseridos no mesmo scroll (após os poderes)
local EspToggle = Instance.new('TextButton', settingsScroll)
EspToggle.Size = UDim2.new(1, -30, 0, 32)
EspToggle.Position = UDim2.new(0, 14, 0, yPos + 10)
EspToggle.BackgroundColor3 = Color3.fromRGB(44, 102, 110)
EspToggle.TextColor3 = Color3.new(1, 1, 1)
EspToggle.Font = Enum.Font.GothamBold
EspToggle.TextSize = 18
EspToggle.Text = '⚪ ESP PLAYERS'
EspToggle.BorderSizePixel = 0
Instance.new('UICorner', EspToggle).CornerRadius = UDim.new(0, 8)
yPos = yPos + 52

local XrayToggle = Instance.new('TextButton', settingsScroll)
XrayToggle.Size = UDim2.new(1, -30, 0, 32)
XrayToggle.Position = UDim2.new(0, 14, 0, yPos - 10)
XrayToggle.BackgroundColor3 = Color3.fromRGB(54, 84, 102)
XrayToggle.TextColor3 = Color3.fromRGB(212, 230, 255)
XrayToggle.Font = Enum.Font.GothamBold
XrayToggle.TextSize = 18
XrayToggle.Text = '⚪ X-RAY BASE'
XrayToggle.BorderSizePixel = 0
Instance.new('UICorner', XrayToggle).CornerRadius = UDim.new(0, 8)
yPos = yPos + 42

-- Ajusta CanvasSize do settingsScroll para permitir rolagem correta
-- Como usamos AutomaticCanvasSize.Y, CanvasSize não é estritamente necessário,
-- mas para compatibilidade, definimos um mínimo baseado no yPos:
settingsScroll.CanvasSize = UDim2.new(0, 0, 0, math.max(200, yPos + 20))

-- == Core Spam Logic ==
local function ExecutePlayer(plr)
    if not Remote then
        return
    end
    for _, cmd in ipairs(AllCommands) do
        if SelectedCommands[cmd:lower()] then
            pcall(function()
                Remote:FireServer(plr, cmd)
            end)
        end
    end
    task.delay(0.30, function()
        pcall(function()
            Remote:FireServer(plr, 'jail')
        end)
    end)
end

local function Refresh()
    scroll:ClearAllChildren()
    local y = 0
    for _, plr in ipairs(Players:GetPlayers()) do
        local button = Instance.new('Frame', scroll)
        button.Size = UDim2.new(1, -20, 0, 55)
        button.Position = UDim2.new(0, 10, 0, y)
        button.BackgroundColor3 = Color3.fromRGB(45, 45, 45)
        button.BorderSizePixel = 0
        Instance.new('UICorner', button).CornerRadius = UDim.new(0, 8)

        local img = Instance.new('ImageLabel', button)
        img.Size = UDim2.new(0, 45, 0, 45)
        img.Position = UDim2.new(0, 5, 0, 5)
        img.BackgroundTransparency = 1
        img.Image = 'rbxthumb://type=AvatarHeadShot&id='
            .. plr.UserId
            .. '&w=100&h=100'
        Instance.new('UICorner', img).CornerRadius = UDim.new(0, 50)

        local name = Instance.new('TextLabel', button)
        name.Size = UDim2.new(1, -60, 1, 0)
        name.Position = UDim2.new(0, 55, 0, 0)
        name.Text = plr.DisplayName
        name.Font = Enum.Font.GothamBold
        name.TextSize = 22
        name.TextColor3 = Color3.fromRGB(255, 255, 255)
        name.BackgroundTransparency = 1
        name.TextXAlignment = Enum.TextXAlignment.Left

        local click = Instance.new('TextButton', button)
        click.Size = UDim2.new(1, 0, 1, 0)
        click.BackgroundTransparency = 1
        click.Text = ''
        click.MouseButton1Click:Connect(function()
            ExecutePlayer(plr)
        end)

        y = y + 60
    end
    scroll.CanvasSize = UDim2.new(0, 0, 0, y)
end

Players.PlayerAdded:Connect(Refresh)
Players.PlayerRemoving:Connect(Refresh)
Refresh()

-- Visibilidade inicial
settings.Visible = false
main.Visible = true
settings.Position = main.Position

-- Botões de alternância entre main e settings
settingsBtn.MouseButton1Click:Connect(function()
    main.Visible = false
    settings.Visible = true
end)

backBtn.MouseButton1Click:Connect(function()
    settings.Visible = false
    main.Visible = true
end)

-- Mantive o comportamento original do minimize
minimize.MouseButton1Click:Connect(function()
    local minimized = main.Size.Y.Offset == 45
    if not minimized then
        main:TweenSize(
            UDim2.new(0, 260, 0, 45),
            Enum.EasingDirection.Out,
            Enum.EasingStyle.Quad,
            0.25,
            true
        )
        scroll.Visible = false
    else
        main:TweenSize(
            UDim2.new(0, 260, 0, 340),
            Enum.EasingDirection.Out,
            Enum.EasingStyle.Quad,
            0.25,
            true
        )
        scroll.Visible = true
    end
end)

-- ========== ESP SYSTEM ==========
local function destroyEspForChar(char)
    if char:FindFirstChild('ESP_Tag') then
        char.ESP_Tag:Destroy()
    end
    if char:FindFirstChild('ESP_Highlight') then
        char.ESP_Highlight:Destroy()
    end
end

local function createTag(player, character)
    if not ESP_ENABLED then
        return
    end
    if not player or not character then
        return
    end
    if character:FindFirstChild('ESP_Tag') then
        return
    end

    local root = character:FindFirstChild('HumanoidRootPart')
    if not root then
        return
    end

    local billboard = Instance.new('BillboardGui')
    billboard.Name = 'ESP_Tag'
    billboard.Adornee = root
    billboard.Size = UDim2.new(0, 80, 0, 28)
    billboard.StudsOffset = Vector3.new(0, 2.4, 0)
    billboard.AlwaysOnTop = true

    local bg = Instance.new('ImageLabel')
    bg.Size = UDim2.new(0, 28, 0, 28)
    bg.Position = UDim2.new(0.5, -14, 0.5, -14)
    bg.BackgroundTransparency = 1
    bg.Image = 'rbxassetid://11435511218'
    bg.ImageColor3 = Color3.new(0, 0, 0)
    bg.ZIndex = 1
    bg.BorderSizePixel = 1
    bg.BorderColor3 = Color3.new(1, 1, 1)
    bg.Parent = billboard

    local lbl = Instance.new('TextLabel')
    lbl.Size = UDim2.new(1, 0, 1, 0)
    lbl.Position = UDim2.new(0, 0, 0, 0)
    lbl.BackgroundTransparency = 1
    lbl.TextScaled = true
    lbl.Font = Enum.Font.GothamBold
    lbl.TextColor3 = Color3.new(1, 1, 1)
    lbl.TextStrokeTransparency = 0.8
    lbl.TextStrokeColor3 = Color3.new(0, 0, 0)
    lbl.Text = string.sub(player.DisplayName or player.Name, 1, 12)
    lbl.ZIndex = 2
    lbl.Parent = billboard

    billboard.Parent = character
end

local function createHighlight(character)
    if not ESP_ENABLED then
        return
    end
    if character:FindFirstChild('ESP_Highlight') then
        return
    end

    local highlight = Instance.new('Highlight')
    highlight.Name = 'ESP_Highlight'
    highlight.FillColor = Color3.fromRGB(0, 255, 255)
    highlight.OutlineColor = Color3.fromRGB(20, 102, 255)
    highlight.FillTransparency = 0.2
    highlight.OutlineTransparency = 0.03
    highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
    highlight.Adornee = character
    highlight.Parent = character
end

local EspConns = {}

local function enableEsp()
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= LocalPlayer and plr.Character then
            createTag(plr, plr.Character)
            createHighlight(plr.Character)
        end
        EspConns[#EspConns + 1] = plr.CharacterAdded:Connect(function(char)
            createTag(plr, char)
            createHighlight(char)
        end)
    end

    EspConns[#EspConns + 1] = Players.PlayerAdded:Connect(function(plr)
        if plr ~= LocalPlayer and plr.Character then
            createTag(plr, plr.Character)
            createHighlight(plr.Character)
        end
        EspConns[#EspConns + 1] = plr.CharacterAdded:Connect(function(char)
            createTag(plr, char)
            createHighlight(char)
        end)
    end)

    EspConns[#EspConns + 1] = Players.PlayerRemoving:Connect(function(plr)
        if plr ~= LocalPlayer and plr.Character then
            destroyEspForChar(plr.Character)
        end
    end)
end

local function disableEsp()
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= LocalPlayer and plr.Character then
            destroyEspForChar(plr.Character)
        end
    end
    for _, conn in ipairs(EspConns) do
        pcall(function()
            conn:Disconnect()
        end)
    end
    EspConns = {}
end

EspToggle.MouseButton1Click:Connect(function()
    ESP_ENABLED = not ESP_ENABLED
    EspToggle.Text = (ESP_ENABLED and '🟢' or '⚪') .. ' ESP PLAYERS'
    if ESP_ENABLED then
        enableEsp()
    else
        disableEsp()
    end
end)

-- ========== XRAY SYSTEM ==========
local XRayConn

local function setPartVisible(obj, state)
    if obj:IsA('BasePart') then
        if state == 'xray' then
            if obj.Name == 'Hitbox' then
                obj.Transparency = 1
            else
                obj.Transparency = 0.5
            end
        elseif state == 'default' then
            obj.Transparency = 0
        end
    end
end

local function applyXray(state)
    local plots = Workspace:FindFirstChild('Plots')
    if not plots then
        return
    end

    for _, plot in ipairs(plots:GetChildren()) do
        local decorations = plot:FindFirstChild('Decorations')
        local animals = plot:FindFirstChild('AnimalPodiums')

        if decorations then
            for _, obj in ipairs(decorations:GetDescendants()) do
                setPartVisible(obj, state)
            end
        end
        if animals then
            for _, obj in ipairs(animals:GetDescendants()) do
                setPartVisible(obj, state)
            end
        end
    end
end

local function enableXray()
    if XRayConn then
        return
    end
    XRayConn = game:GetService('RunService').RenderStepped:Connect(function()
        applyXray('xray')
    end)
end

local function disableXray()
    if XRayConn then
        XRayConn:Disconnect()
        XRayConn = nil
        applyXray('default')
    end
end

XrayToggle.MouseButton1Click:Connect(function()
    XRAY_ENABLED = not XRAY_ENABLED
    XrayToggle.Text = (XRAY_ENABLED and '🟢' or '⚪') .. ' X-RAY BASE'
    if XRAY_ENABLED then
        enableXray()
    else
        disableXray()
    end
end)

print(
    '[BERSKS] Hub com engrenagem visível, scroll de opções, e botão de voltar sempre visível.'
)
