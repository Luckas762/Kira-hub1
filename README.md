-- Kira Hub - Anti-Detect Edition V3.3 (Corrigido Noclip e Escadas)
print("[Kira Hub] Carregando versão corrigida e otimizada...")

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Workspace = game:GetService("Workspace")
local Lighting = game:GetService("Lighting")
local MarketplaceService = game:GetService("MarketplaceService")
local Teams = game:GetService("Teams")
local Player = Players.LocalPlayer
local Camera = Workspace.CurrentCamera

-- ========================= ANTI-DETECT: NOMES ALEATÓRIOS =========================
local function randomString()
    local length = math.random(10, 20)
    local array = {}
    for i = 1, length do
        array[i] = string.char(math.random(32, 126))
    end
    return table.concat(array)
end

-- GUI com proteção anti-detect
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = randomString()
ScreenGui.ResetOnSpawn = false

if syn and syn.protect_gui then
    syn.protect_gui(ScreenGui)
elseif gethui then
    ScreenGui.Parent = gethui()
else
    ScreenGui.Parent = Player:WaitForChild("PlayerGui")
end

-- ========================= GUI DO ESP (2D) =========================
local ESPGui = Instance.new("ScreenGui")
ESPGui.Name = randomString()
ESPGui.ResetOnSpawn = false
ESPGui.IgnoreGuiInset = true 
ESPGui.DisplayOrder = 1
if syn and syn.protect_gui then syn.protect_gui(ESPGui) elseif gethui then ESPGui.Parent = gethui() else ESPGui.Parent = Player:WaitForChild("PlayerGui") end

-- ================= BARRA DE ATALHOS (SHORTCUTS) =================
local ShortcutFrame = Instance.new("Frame", ScreenGui)
ShortcutFrame.Name = randomString()
ShortcutFrame.Size = UDim2.new(0, 150, 0, 0)
ShortcutFrame.Position = UDim2.new(0, 15, 0.6, 0)
ShortcutFrame.BackgroundTransparency = 1
local ShortcutLayout = Instance.new("UIListLayout", ShortcutFrame)
ShortcutLayout.Padding = UDim.new(0, 5)
ShortcutLayout.SortOrder = Enum.SortOrder.LayoutOrder

local function makeShortcutDraggable(button, toggleFunc)
    local dragging = false
    local dragStart, startPos
    local activeInput = nil
    local hasMoved = false

    button.InputBegan:Connect(function(input)
        if dragging then return end
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            activeInput = input
            dragStart = input.Position
            hasMoved = false
            local absPos = button.AbsolutePosition
            startPos = UDim2.new(0, absPos.X, 0, absPos.Y)
            button.Parent = ScreenGui
            button.Position = startPos
        end
    end)

    local inputChangedConn = UIS.InputChanged:Connect(function(input)
        if dragging and input == activeInput then
            local delta = input.Position - dragStart
            if delta.Magnitude > 5 then
                hasMoved = true
                button.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
            end
        end
    end)

    local inputEndedConn = UIS.InputEnded:Connect(function(input)
        if dragging and input == activeInput then
            dragging = false
            activeInput = nil
            if not hasMoved and toggleFunc then
                toggleFunc()
            end
        end
    end)

    button.Destroying:Connect(function()
        inputChangedConn:Disconnect()
        inputEndedConn:Disconnect()
    end)
end

-- ================= PAINEL =================
local MainFrame = Instance.new("Frame", ScreenGui)
MainFrame.Name = randomString()
MainFrame.Size = UDim2.new(0, 420, 0, 300)
MainFrame.Position = UDim2.new(0.5, -210, 0.5, -150)
MainFrame.BackgroundColor3 = Color3.fromRGB(0,0,0)
MainFrame.BackgroundTransparency = 0.35
MainFrame.Visible = false
MainFrame.Active = true
Instance.new("UICorner", MainFrame).CornerRadius = UDim.new(0,12)

local panelStroke = Instance.new("UIStroke", MainFrame)
panelStroke.Name = randomString()
panelStroke.Thickness = 3
panelStroke.Color = Color3.fromRGB(0,255,120)

local panelTitle = Instance.new("TextLabel", MainFrame)
panelTitle.Name = randomString()
panelTitle.Size = UDim2.new(1, -20, 0, 35)
panelTitle.Position = UDim2.new(0, 10, 0, 10)
panelTitle.BackgroundTransparency = 1
panelTitle.Text = "Kira Hub"
panelTitle.TextColor3 = Color3.fromRGB(255,255,255)
panelTitle.TextSize = 18
panelTitle.Font = Enum.Font.GothamBold
panelTitle.TextXAlignment = Enum.TextXAlignment.Left

-- ================= ARRASTAR PAINEL PELO BORDO =================
local draggingPanel = false
local dragStart, startPos
local activePanelInput = nil
local BORDER_SIZE = 12

MainFrame.InputBegan:Connect(function(input)
	if draggingPanel then return end
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		local mousePos = input.Position
		local framePos = MainFrame.AbsolutePosition
		local frameSize = MainFrame.AbsoluteSize
		if mousePos.X - framePos.X <= BORDER_SIZE or
		   framePos.X + frameSize.X - mousePos.X <= BORDER_SIZE or
		   mousePos.Y - framePos.Y <= BORDER_SIZE or
		   framePos.Y + frameSize.Y - mousePos.Y <= BORDER_SIZE then
			draggingPanel = true
			activePanelInput = input
			dragStart = input.Position
			startPos = MainFrame.Position
		end
	end
end)

UIS.InputChanged:Connect(function(input)
	if draggingPanel and input == activePanelInput then
		local delta = input.Position - dragStart
		MainFrame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
	end
end)

UIS.InputEnded:Connect(function(input)
	if draggingPanel and input == activePanelInput then
		draggingPanel = false
		activePanelInput = nil
	end
end)

-- ================= BOLHA =================
local bubble = Instance.new("TextButton")
bubble.Name = randomString()
bubble.Parent = ScreenGui
bubble.Size = UDim2.new(0, 200, 0, 45)
bubble.Position = UDim2.new(0, 15, 0.5, 0)
bubble.BackgroundColor3 = Color3.fromRGB(0,0,0)
bubble.BackgroundTransparency = 0.4
bubble.Text = ""
bubble.AutoButtonColor = false
bubble.ZIndex = 10
bubble.Active = true
Instance.new("UICorner", bubble).CornerRadius = UDim.new(0,14)

local bubbleStroke = Instance.new("UIStroke")
bubbleStroke.Name = randomString()
bubbleStroke.Parent = bubble
bubbleStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
bubbleStroke.Thickness = 3
bubbleStroke.Color = Color3.fromRGB(0,255,120)
bubbleStroke.Transparency = 0

local function setBubbleState(open)
	if open then bubbleStroke.Color = Color3.fromRGB(0,255,120)
	else bubbleStroke.Color = Color3.fromRGB(0,0,0) end
end

local nameLabel = Instance.new("TextLabel")
nameLabel.Name = randomString()
nameLabel.Parent = bubble
nameLabel.Size = UDim2.new(1,0,1,0)
nameLabel.BackgroundTransparency = 1
nameLabel.Text = "Kira Hub"
nameLabel.TextColor3 = Color3.fromRGB(255,255,255)
nameLabel.TextSize = 18
nameLabel.Font = Enum.Font.GothamBold

local painelAberto = false
local draggingBubble = false
local dragStartB, startPosB, moved
local activeBubbleInput = nil

local function openPanel()
	MainFrame.Visible = true
	MainFrame.Position = UDim2.new(0.5, -210, 0.5, -170)
	MainFrame.BackgroundTransparency = 1
	local tweenInfo = TweenInfo.new(0.3, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
	local goal = {Position = UDim2.new(0.5, -210, 0.5, -150), BackgroundTransparency = 0.35}
	TweenService:Create(MainFrame, tweenInfo, goal):Play()
end

local function closePanel()
	local tweenInfo = TweenInfo.new(0.3, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
	local goal = {Position = UDim2.new(0.5, -210, 0.5, -170), BackgroundTransparency = 1}
	local tween = TweenService:Create(MainFrame, tweenInfo, goal)
	tween:Play()
	tween.Completed:Connect(function() MainFrame.Visible = false end)
end

bubble.InputBegan:Connect(function(input)
	if draggingBubble then return end
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		draggingBubble = true
		activeBubbleInput = input
		dragStartB = input.Position
		startPosB = bubble.Position
		moved = false
	end
end)

UIS.InputChanged:Connect(function(input)
	if draggingBubble and input == activeBubbleInput then
		local delta = input.Position - dragStartB
		if math.abs(delta.X) > 5 or math.abs(delta.Y) > 5 then
			moved = true
			bubble.Position = UDim2.new(startPosB.X.Scale, startPosB.X.Offset + delta.X, startPosB.Y.Scale, startPosB.Y.Offset + delta.Y)
		end
	end
end)

UIS.InputEnded:Connect(function(input)
	if draggingBubble and input == activeBubbleInput then
		draggingBubble = false
		activeBubbleInput = nil
		if not moved then
			painelAberto = not painelAberto
			if painelAberto then openPanel() else closePanel() end
			setBubbleState(painelAberto)
		end
	end
end)

setBubbleState(false)

-- ================= ABAS =================
local TabsFrame = Instance.new("Frame", MainFrame)
TabsFrame.Name = randomString()
TabsFrame.Size = UDim2.new(1, -20, 0, 40)
TabsFrame.Position = UDim2.new(0, 10, 0, 50)
TabsFrame.BackgroundTransparency = 1

local ContentFrame = Instance.new("Frame", MainFrame)
ContentFrame.Name = randomString()
ContentFrame.Size = UDim2.new(1, -20, 1, -110)
ContentFrame.Position = UDim2.new(0, 10, 0, 100)
ContentFrame.BackgroundTransparency = 1
ContentFrame.ClipsDescendants = true

local function createTab(name, x)
	local b = Instance.new("TextButton", TabsFrame)
	b.Name = randomString()
	b.Size = UDim2.new(0, 95, 1, 0)
	b.Position = UDim2.new(0, x, 0, 0)
	b.BackgroundColor3 = Color3.fromRGB(25,25,25)
	b.TextColor3 = Color3.fromRGB(255,255,255)
	b.Font = Enum.Font.GothamBold
	b.TextSize = 14
	b.Text = name
	Instance.new("UICorner", b).CornerRadius = UDim.new(0,8)
	return b
end

local function createPage()
	local p = Instance.new("ScrollingFrame", ContentFrame)
	p.Name = randomString()
	p.Size = UDim2.new(1,0,1,0)
	p.Visible = false
	p.BackgroundTransparency = 1
	p.ScrollBarThickness = 6
	p.CanvasSize = UDim2.new(0,0,0,0)
	p.AutomaticCanvasSize = Enum.AutomaticSize.Y
	p.ScrollBarImageColor3 = Color3.fromRGB(0,255,120)
	return p
end

local visualTab = createTab("Visual",0)
local moveTab = createTab("Movimento",100)
local tpTab = createTab("Teleporte",200)
local configTab = createTab("Config",300)

local visualPage = createPage()
local movePage = createPage()
local tpPage = createPage()
local configPage = createPage()

local function switchTab(page)
	for _,v in pairs(ContentFrame:GetChildren()) do
		if v:IsA("ScrollingFrame") then v.Visible = false end
	end
	page.Visible = true
end

visualTab.MouseButton1Click:Connect(function() switchTab(visualPage) end)
moveTab.MouseButton1Click:Connect(function() switchTab(movePage) end)
tpTab.MouseButton1Click:Connect(function() switchTab(tpPage) end)
configTab.MouseButton1Click:Connect(function() switchTab(configPage) end)

switchTab(visualPage)

-- ================= SISTEMA DE ATALHOS (INTEGRADO) =================
local function createButton(parent, text, y, callback, isTrigger)
    local btnContainer = Instance.new("Frame", parent)
    btnContainer.Name = randomString()
    btnContainer.Size = UDim2.new(1, -10, 0, 35)
    btnContainer.Position = UDim2.new(0, 5, 0, y)
    btnContainer.BackgroundTransparency = 1

    local shortcutToggle = Instance.new("TextButton", btnContainer)
    shortcutToggle.Name = randomString()
    shortcutToggle.Size = UDim2.new(0, 20, 0, 20)
    shortcutToggle.Position = UDim2.new(0, 5, 0.5, -10)
    shortcutToggle.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
    shortcutToggle.Text = ""
    Instance.new("UICorner", shortcutToggle).CornerRadius = UDim.new(0, 4)
    local checkMark = Instance.new("Frame", shortcutToggle)
    checkMark.Name = randomString()
    checkMark.Size = UDim2.new(0.6, 0, 0.6, 0)
    checkMark.Position = UDim2.new(0.2, 0, 0.2, 0)
    checkMark.BackgroundColor3 = Color3.fromRGB(0, 255, 120)
    checkMark.Visible = false
    Instance.new("UICorner", checkMark).CornerRadius = UDim.new(0, 2)

    local btn = Instance.new("TextButton", btnContainer)
    btn.Name = randomString()
    btn.Size = UDim2.new(1, -35, 1, 0)
    btn.Position = UDim2.new(0, 30, 0, 0)
    btn.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
    btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 14
    btn.Text = text
    btn.AutoButtonColor = false
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 8)
    local stroke = Instance.new("UIStroke", btn)
    stroke.Name = randomString()
    stroke.Thickness = 2
    stroke.Color = Color3.fromRGB(0, 0, 0)

    local on = false
    local shortcutBtn = nil
    local sStroke = nil

    local function toggle(state)
        if state == nil then on = not on else on = state end
        stroke.Color = on and Color3.fromRGB(0, 255, 120) or Color3.fromRGB(0, 0, 0)
        if sStroke then
            sStroke.Color = on and Color3.fromRGB(0, 255, 120) or Color3.fromRGB(0, 0, 0)
        end
        if callback then callback(on) end
        if isTrigger and on then
            task.wait(0.1)
            on = false
            stroke.Color = Color3.fromRGB(0, 0, 0)
            if sStroke then sStroke.Color = Color3.fromRGB(0, 0, 0) end
        end
    end

    btn.MouseButton1Click:Connect(function() toggle() end)

    shortcutToggle.MouseButton1Click:Connect(function()
        checkMark.Visible = not checkMark.Visible
        if checkMark.Visible then
            shortcutBtn = Instance.new("TextButton", ShortcutFrame)
            shortcutBtn.Name = randomString()
            shortcutBtn.Size = UDim2.new(0, 140, 0, 30)
            shortcutBtn.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
            shortcutBtn.BackgroundTransparency = 0.4
            shortcutBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
            shortcutBtn.Font = Enum.Font.GothamBold
            shortcutBtn.TextSize = 12
            shortcutBtn.Text = text
            Instance.new("UICorner", shortcutBtn).CornerRadius = UDim.new(0, 6)
            sStroke = Instance.new("UIStroke", shortcutBtn)
            sStroke.Name = randomString()
            sStroke.Thickness = 2
            sStroke.Color = on and Color3.fromRGB(0, 255, 120) or Color3.fromRGB(0, 0, 0)
            makeShortcutDraggable(shortcutBtn, function() toggle() end)
        else
            if shortcutBtn then shortcutBtn:Destroy(); shortcutBtn = nil; sStroke = nil end
        end
        ShortcutFrame.Size = UDim2.new(0, 150, 0, ShortcutLayout.AbsoluteContentSize.Y)
    end)

    return btn
end

-- ============================
-- ========== VISUAL ==========
-- ============================

local estados = {
    espJogadores = false,
    espDistancia = false,
    espBox = false,
    espLinha = false,
    espSkeleton = false,  
    espHealthBar = false, 
    espItensXP = false,
    brilho = false,
    velocidade = false,
    velocidadeValor = 50,
    puloInfinito = false,
    noclip = false,
    doubleJump = false,
    trapESP = false,
    autoReviver = false,
    autoEscapar = false,
    teleportJogadores = false,
    fly = false,
    flySpeed = 50
}

-- Variáveis do fly
local flyActive = false
local flyConnection = nil
local noclipFlyConnection = nil
local flyBG = nil
local flyBV = nil
local flyTorso = nil

local function ehKiller(player)
    if player.Team and player.Team.Name == "Killer" then return true end
    local role = player:FindFirstChild("Role")
    if role and role.Value == "Killer" then return true end
    if player.Character and player.Character.Name:lower():find("killer") then return true end
    return false
end

local function aplicarESPJogadores()
    for _, player in pairs(Players:GetPlayers()) do
        if player ~= Player and player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
            local highlight = player.Character:FindFirstChildOfClass("Highlight")
            local head = player.Character:FindFirstChild("Head")
            local billboard = head and head:FindFirstChildOfClass("BillboardGui")

            if estados.espJogadores then
                if not highlight then
                    highlight = Instance.new("Highlight", player.Character)
                    highlight.Name = randomString()
                end
                highlight.Adornee = player.Character
                highlight.OutlineTransparency = 0
                highlight.FillTransparency = 0.5

                if ehKiller(player) then
                    highlight.FillColor = Color3.fromRGB(255, 0, 0)
                    highlight.OutlineColor = Color3.fromRGB(255, 0, 0)
                else
                    highlight.FillColor = Color3.fromRGB(0, 255, 255)
                    highlight.OutlineColor = Color3.fromRGB(0, 255, 255)
                end

                if head then
                    if not billboard then
                        billboard = Instance.new("BillboardGui", head)
                        billboard.Name = randomString()
                        billboard.AlwaysOnTop = true
                        billboard.Size = UDim2.new(0, 100, 0, 20)
                        billboard.StudsOffset = Vector3.new(0, 2, 0)

                        local label = Instance.new("TextLabel", billboard)
                        label.Name = randomString()
                        label.Size = UDim2.new(1, 0, 1, 0)
                        label.BackgroundTransparency = 1
                        label.TextColor3 = Color3.fromRGB(255, 255, 255)
                        label.Font = Enum.Font.GothamBold
                        label.TextSize = 14
                    end
                    local nameLabel2 = billboard:FindFirstChildOfClass("TextLabel")
                    if nameLabel2 then
                        nameLabel2.Text = player.Name
                    end
                end
            else
                if highlight then highlight:Destroy() end
                if billboard then billboard:Destroy() end
            end
        end
    end
end

RunService.RenderStepped:Connect(function()
    if estados.espJogadores and math.random(1, 3) == 1 then
        aplicarESPJogadores()
    elseif not estados.espJogadores then
        aplicarESPJogadores()
    end
end)

createButton(visualPage, "ESP Jogadores (Nome)", 0, function(on)
    estados.espJogadores = on
end)

-- ================= SISTEMA DO ESP DISTÂNCIA =================
local espDistanciaData = {}

local function updateESPDistancia()
    if not estados.espDistancia then
        for p, data in pairs(espDistanciaData) do
            if data.label then data.label.Visible = false end
        end
        return
    end

    local myChar = Player.Character
    local myRoot = myChar and myChar:FindFirstChild("HumanoidRootPart")
    if not myRoot then return end

    for _, player in pairs(Players:GetPlayers()) do
        if player ~= Player and player.Character and player.Character:FindFirstChild("HumanoidRootPart") and player.Character:FindFirstChild("Head") then
            local char = player.Character
            local hrp = char.HumanoidRootPart
            local head = char.Head
            local hum = char:FindFirstChildOfClass("Humanoid")

            if hum and hum.Health > 0 then
                if not espDistanciaData[player] then
                    local label = Instance.new("TextLabel")
                    label.Name = randomString()
                    label.AnchorPoint = Vector2.new(0.5, 0)
                    label.Size = UDim2.new(0, 150, 0, 20)
                    label.BackgroundTransparency = 1
                    label.TextColor3 = Color3.fromRGB(255, 255, 255)
                    label.TextStrokeTransparency = 0.5
                    label.TextStrokeColor3 = Color3.new(0,0,0)
                    label.Font = Enum.Font.Gotham
                    label.TextSize = 11
                    label.Visible = false
                    label.ZIndex = 3
                    label.Parent = ESPGui
                    
                    espDistanciaData[player] = { label = label }
                end
                
                local data = espDistanciaData[player]
                
                local headPos, headOn = Camera:WorldToViewportPoint(head.Position + Vector3.new(0, 0.5, 0))
                local rootPos, rootOn = Camera:WorldToViewportPoint(hrp.Position - Vector3.new(0, 2.8, 0))

                if headOn and rootOn and headPos.Z > 0 and rootPos.Z > 0 then
                    local dist = (myRoot.Position - hrp.Position).Magnitude
                    
                    data.label.Text = "[" .. math.floor(dist) .. "m]"
                    data.label.Position = UDim2.new(0, headPos.X, 0, rootPos.Y + 5)
                    
                    if ehKiller(player) then
                        data.label.TextColor3 = Color3.fromRGB(255, 0, 0)
                    else
                        data.label.TextColor3 = Color3.fromRGB(255, 255, 255)
                    end
                    
                    data.label.Visible = true
                else
                    data.label.Visible = false
                end
            elseif espDistanciaData[player] then
                espDistanciaData[player].label.Visible = false
            end
        end
    end
end

RunService.RenderStepped:Connect(updateESPDistancia)

Players.PlayerRemoving:Connect(function(player)
    if espDistanciaData[player] then
        espDistanciaData[player].label:Destroy()
        espDistanciaData[player] = nil
    end
end)

createButton(visualPage, "ESP Distância", 40, function(on)
    estados.espDistancia = on
end)

-- ================= SISTEMA DO ESP BOX =================
local espBoxes = {}

local function updateESPBoxes()
    if not estados.espBox then
        for p, boxData in pairs(espBoxes) do
            if boxData.frame then boxData.frame.Visible = false end
        end
        return
    end

    for _, player in pairs(Players:GetPlayers()) do
        if player ~= Player and player.Character and player.Character:FindFirstChild("HumanoidRootPart") and player.Character:FindFirstChild("Head") then
            local char = player.Character
            local hrp = char.HumanoidRootPart
            local head = char.Head
            local hum = char:FindFirstChildOfClass("Humanoid")

            if not espBoxes[player] then
                local box = Instance.new("Frame")
                box.Name = randomString()
                box.BackgroundTransparency = 1
                box.BorderSizePixel = 0
                box.Visible = false
                box.ZIndex = 2
                local stroke = Instance.new("UIStroke", box)
                stroke.Name = randomString()
                stroke.Thickness = 1
                box.Parent = ESPGui
                
                espBoxes[player] = { frame = box, stroke = stroke }
            end

            local boxData = espBoxes[player]
            local box = boxData.frame
            local stroke = boxData.stroke

            if hum and hum.Health > 0 then
                local headPos, headOn = Camera:WorldToViewportPoint(head.Position + Vector3.new(0, 0.5, 0))
                local rootPos, rootOn = Camera:WorldToViewportPoint(hrp.Position - Vector3.new(0, 2.8, 0))

                if headOn and rootOn and headPos.Z > 0 and rootPos.Z > 0 then
                    local height = math.abs(rootPos.Y - headPos.Y)
                    local width = height * 0.55

                    box.Position = UDim2.new(0, headPos.X - (width / 2), 0, headPos.Y)
                    box.Size = UDim2.new(0, width, 0, height)
                    box.Visible = true
                    
                    if ehKiller(player) then
                        stroke.Color = Color3.fromRGB(255, 0, 0)
                    else
                        stroke.Color = Color3.fromRGB(0, 255, 255)
                    end
                else
                    box.Visible = false
                end
            else
                box.Visible = false
            end
        end
    end
end

RunService.RenderStepped:Connect(updateESPBoxes)

Players.PlayerRemoving:Connect(function(player)
    if espBoxes[player] then
        espBoxes[player].frame:Destroy()
        espBoxes[player] = nil
    end
end)

createButton(visualPage, "ESP Box", 80, function(on)
    estados.espBox = on
end)

-- ================= SISTEMA DO ESP LINHA (TRACER) =================
local espLinhas = {}

local function drawLine(frame, from, to)
    local delta = to - from
    frame.Size = UDim2.fromOffset(delta.Magnitude, 1)
    frame.Position = UDim2.fromOffset((from.X + to.X) / 2, (from.Y + to.Y) / 2)
    frame.Rotation = math.deg(math.atan2(delta.Y, delta.X))
end

local function updateESPLinhas()
    if not estados.espLinha then
        for p, lineData in pairs(espLinhas) do
            if lineData.line then lineData.line.Visible = false end
        end
        return
    end

    local myChar = Player.Character
    local myRoot = myChar and myChar:FindFirstChild("HumanoidRootPart")
    if not myRoot then return end

    local viewport = Camera.ViewportSize
    local origin = Vector2.new(viewport.X / 2, 0)

    for _, player in pairs(Players:GetPlayers()) do
        if player ~= Player and player.Character and player.Character:FindFirstChild("HumanoidRootPart") and player.Character:FindFirstChild("Head") then
            local char = player.Character
            local hrp = char.HumanoidRootPart
            local head = char.Head
            local hum = char:FindFirstChildOfClass("Humanoid")

            if not espLinhas[player] then
                local line = Instance.new("Frame")
                line.Name = randomString()
                line.AnchorPoint = Vector2.new(0.5, 0.5)
                line.BorderSizePixel = 0
                line.Visible = false
                line.ZIndex = 1
                line.Parent = ESPGui
                espLinhas[player] = { line = line }
            end

            local lineData = espLinhas[player]
            local line = lineData.line

            if hum and hum.Health > 0 then
                local headPos, headOn = Camera:WorldToViewportPoint(head.Position + Vector3.new(0, 0.5, 0))
                local rootPos, rootOn = Camera:WorldToViewportPoint(hrp.Position - Vector3.new(0, 2.8, 0))

                if headOn and rootOn and headPos.Z > 0 and rootPos.Z > 0 then
                    local target = Vector2.new(headPos.X, headPos.Y)
                    
                    if ehKiller(player) then
                        line.BackgroundColor3 = Color3.fromRGB(255, 0, 0)
                    else
                        line.BackgroundColor3 = Color3.fromRGB(0, 255, 255)
                    end
                    
                    line.BackgroundTransparency = 0.2
                    drawLine(line, origin, target)
                    line.Visible = true
                else
                    line.Visible = false
                end
            else
                line.Visible = false
            end
        end
    end
end

RunService.RenderStepped:Connect(updateESPLinhas)

Players.PlayerRemoving:Connect(function(player)
    if espLinhas[player] then
        espLinhas[player].line:Destroy()
        espLinhas[player] = nil
    end
end)

createButton(visualPage, "ESP Linha", 120, function(on)
    estados.espLinha = on
end)

-- ================= SISTEMA DO ESP SKELETON (Esqueleto 2D) =================
local espSkeletonData = {}

local function drawSkelLine(frame, p1, p2)
    if not p1 or not p2 then
        if frame then frame.Visible = false end
        return
    end
    local delta = p2 - p1
    frame.Size = UDim2.fromOffset(delta.Magnitude, 1)
    frame.Position = UDim2.fromOffset((p1.X + p2.X) / 2, (p1.Y + p2.Y) / 2)
    frame.Rotation = math.deg(math.atan2(delta.Y, delta.X))
    frame.Visible = true
end

local function updateESPSkeleton()
    if not estados.espSkeleton then
        for p, data in pairs(espSkeletonData) do
            for _, line in pairs(data.lines) do line.Visible = false end
        end
        return
    end

    for _, player in pairs(Players:GetPlayers()) do
        if player ~= Player and player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
            local char = player.Character
            local hum = char:FindFirstChildOfClass("Humanoid")

            if hum and hum.Health > 0 then
                if not espSkeletonData[player] then
                    local lines = {}
                    for i = 1, 10 do
                        local line = Instance.new("Frame")
                        line.Name = randomString()
                        line.AnchorPoint = Vector2.new(0.5, 0.5)
                        line.BorderSizePixel = 0
                        line.Visible = false
                        line.ZIndex = 1
                        line.Parent = ESPGui
                        table.insert(lines, line)
                    end
                    espSkeletonData[player] = { lines = lines }
                end
                
                local lines = espSkeletonData[player].lines
                
                local function getBonePos(boneName)
                    local part = char:FindFirstChild(boneName)
                    if part then
                        local p, on = Camera:WorldToViewportPoint(part.Position)
                        if on and p.Z > 0 then return Vector2.new(p.X, p.Y) end
                    end
                    return nil
                end
                
                local head = getBonePos("Head")
                local upperTorso = getBonePos("UpperTorso") or getBonePos("Torso")
                local lowerTorso = getBonePos("LowerTorso") or upperTorso
                local leftArm = getBonePos("LeftUpperArm") or getBonePos("Left Arm")
                local leftHand = getBonePos("LeftLowerArm") or getBonePos("Left Arm")
                local rightArm = getBonePos("RightUpperArm") or getBonePos("Right Arm")
                local rightHand = getBonePos("RightLowerArm") or getBonePos("Right Arm")
                local leftLeg = getBonePos("LeftUpperLeg") or getBonePos("Left Leg")
                local leftFoot = getBonePos("LeftLowerLeg") or getBonePos("Left Leg")
                local rightLeg = getBonePos("RightUpperLeg") or getBonePos("Right Leg")
                local rightFoot = getBonePos("RightLowerLeg") or getBonePos("Right Leg")
                
                local connections = {
                    {head, upperTorso},
                    {upperTorso, lowerTorso},
                    {upperTorso, leftArm}, {leftArm, leftHand},
                    {upperTorso, rightArm}, {rightArm, rightHand},
                    {lowerTorso, leftLeg}, {leftLeg, leftFoot},
                    {lowerTorso, rightLeg}, {rightLeg, rightFoot}
                }
                
                for i, conn in ipairs(connections) do
                    local line = lines[i]
                    if line then
                        drawSkelLine(line, conn[1], conn[2])
                        if ehKiller(player) then
                            line.BackgroundColor3 = Color3.fromRGB(255, 0, 0)
                        else
                            line.BackgroundColor3 = Color3.fromRGB(0, 255, 255)
                        end
                    end
                end
            else
                if espSkeletonData[player] then
                    for _, line in pairs(espSkeletonData[player].lines) do line.Visible = false end
                end
            end
        end
    end
end

RunService.RenderStepped:Connect(updateESPSkeleton)

Players.PlayerRemoving:Connect(function(player)
    if espSkeletonData[player] then
        for _, line in pairs(espSkeletonData[player].lines) do line:Destroy() end
        espSkeletonData[player] = nil
    end
end)

createButton(visualPage, "ESP Skeleton", 160, function(on)
    estados.espSkeleton = on
end)

-- ================= SISTEMA DO ESP HEALTH BAR (Barra de Vida 2D) =================
local espHealthBarData = {}

local function updateESPHealthBar()
    if not estados.espHealthBar then
        for p, data in pairs(espHealthBarData) do
            if data.back then data.back.Visible = false end
            if data.bar then data.bar.Visible = false end
        end
        return
    end

    for _, player in pairs(Players:GetPlayers()) do
        if player ~= Player and player.Character and player.Character:FindFirstChild("HumanoidRootPart") and player.Character:FindFirstChild("Head") then
            local char = player.Character
            local hrp = char.HumanoidRootPart
            local head = char.Head
            local hum = char:FindFirstChildOfClass("Humanoid")

            if hum and hum.Health > 0 then
                if not espHealthBarData[player] then
                    local back = Instance.new("Frame")
                    back.Name = randomString()
                    back.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
                    back.BackgroundTransparency = 0.5
                    back.BorderSizePixel = 0
                    back.Visible = false
                    back.ZIndex = 4
                    back.Parent = ESPGui
                    Instance.new("UICorner", back).CornerRadius = UDim.new(0, 1)
                    
                    local bar = Instance.new("Frame")
                    bar.Name = randomString()
                    bar.BackgroundColor3 = Color3.fromRGB(0, 255, 0)
                    bar.BorderSizePixel = 0
                    bar.Visible = false
                    bar.ZIndex = 5
                    bar.AnchorPoint = Vector2.new(0, 1)
                    bar.Parent = back
                    Instance.new("UICorner", bar).CornerRadius = UDim.new(0, 1)
                    
                    espHealthBarData[player] = { back = back, bar = bar }
                end
                
                local data = espHealthBarData[player]
                
                local headPos, headOn = Camera:WorldToViewportPoint(head.Position + Vector3.new(0, 0.5, 0))
                local rootPos, rootOn = Camera:WorldToViewportPoint(hrp.Position - Vector3.new(0, 2.8, 0))

                if headOn and rootOn and headPos.Z > 0 and rootPos.Z > 0 then
                    local height = math.abs(rootPos.Y - headPos.Y)
                    local width = height * 0.55
                    
                    local boxPosX = headPos.X - (width / 2)
                    
                    local healthPercent = math.clamp(hum.Health / hum.MaxHealth, 0, 1)
                    
                    data.back.Position = UDim2.new(0, boxPosX - 6, 0, headPos.Y)
                    data.back.Size = UDim2.new(0, 3, 0, height)
                    data.back.Visible = true
                    
                    data.bar.Size = UDim2.new(1, 0, healthPercent, 0)
                    data.bar.Position = UDim2.new(0, 0, 1, 0)
                    data.bar.BackgroundColor3 = Color3.fromRGB(255 - (healthPercent * 255), healthPercent * 255, 0)
                    data.bar.Visible = true
                else
                    data.back.Visible = false
                    data.bar.Visible = false
                end
            elseif espHealthBarData[player] then
                espHealthBarData[player].back.Visible = false
                espHealthBarData[player].bar.Visible = false
            end
        end
    end
end

RunService.RenderStepped:Connect(updateESPHealthBar)

Players.PlayerRemoving:Connect(function(player)
    if espHealthBarData[player] then
        espHealthBarData[player].back:Destroy()
        espHealthBarData[player] = nil
    end
end)

createButton(visualPage, "ESP Health Bar", 200, function(on)
    estados.espHealthBar = on
end)

-- ========================= ESP ITENS (LOOTSPAWNS) =========================
-- Lógica atualizada: reconhece Models diretos e ignora objetos desconhecidos/valor zero.

local lootTraducoes = {
    lighter = "Isqueiro", rusty_lantern = "Lanterna Enferrujada", gas_can = "Galão de Gasolina",
    green_bottle = "Garrafa Verde", shattered_bottle = "Garrafa Estilhaçada", broken_bottle = "Garrafa Quebrada",
    shattered_shades = "Óculos Estilhaçados", broken_bulb = "Lâmpada Quebrada", pickaxe = "Picareta",
    rusty_pipe = "Cano Enferrujado", rusty_cleaver = "Cutelo Enferrujado", busted_boombox = "Rádio Quebrado",
    car_engine = "Motor de Carro", tire = "Pneu", trophy = "Troféu", binoculars = "Binóculos",
    welding_goggles = "Óculos de Solda", smartphone = "Celular", smartwatch = "Relógio Inteligente",
    laptop = "Notebook", apocalypse_helmet = "Capacete do Apocalipse", golden_pocket_watch = "Relógio Dourado",
    golden_compass = "Bússola Dourada", gold_bars = "Barras de Ouro", pendant = "Pingente Flutuante",
    treasure_chest = "Baú do Tesouro", direwick_ticket_2026 = "Bilhete Direwick",
    halloween_candy_orange = "Doce Laranja", halloween_candy_purple = "Doce Roxo",
    halloween_candy_red = "Doce Vermelho", halloween_candy_green = "Doce Verde",
    halloween_candy_yellow = "Doce Amarelo", halloween_candy_blue = "Doce Azul",
    halloween_candy_teal = "Doce Ciano", halloween_candy_hot_pink = "Doce Rosa",
    halloween_candy_gold = "Doce Dourado", halloween_candy_ghost_white = "Doce Fantasma"
}

local lootCoresPorValor = {
    [1] = Color3.fromRGB(255, 255, 255),
    [3] = Color3.fromRGB(0, 150, 255),
    [5] = Color3.fromRGB(255, 60, 60),
    [7] = Color3.fromRGB(255, 140, 0),
    [15] = Color3.fromRGB(170, 0, 255),
    [40] = Color3.fromRGB(255, 215, 0),
    [200] = Color3.fromRGB(255, 0, 255)
}

local lootDatabaseItems = {}
local lootAssinaturas = {}
local lootESPData = {}
local lootPastasRegistradas = {}
local lootConexoes = {}
local lootAtivoAnterior = false

local function lootNormalizar(chave)
    return tostring(chave or ""):lower():gsub("_loot$", ""):gsub("%s+", "_"):gsub("[^%w_]", "")
end

local function lootLimpar()
    for _, conexao in ipairs(lootConexoes) do
        pcall(function() conexao:Disconnect() end)
    end
    table.clear(lootConexoes)
    table.clear(lootPastasRegistradas)

    for modelo, dados in pairs(lootESPData) do
        pcall(function()
            if dados.highlight then dados.highlight:Destroy() end
            if dados.billboard then dados.billboard:Destroy() end
        end)
        lootESPData[modelo] = nil
    end
end

local function lootCarregarDatabase()
    table.clear(lootDatabaseItems)

    local itemDatabases = ReplicatedStorage:FindFirstChild("ItemDatabases")
        or ReplicatedStorage:WaitForChild("ItemDatabases", 5)
    local lootModule = itemDatabases and (itemDatabases:FindFirstChild("Loot")
        or itemDatabases:WaitForChild("Loot", 3))
    if not lootModule then
        warn("[ESP Itens] ReplicatedStorage.ItemDatabases.Loot não foi encontrado.")
        return
    end

    local ok, lootDb = pcall(require, lootModule)
    if not ok or type(lootDb) ~= "table" then
        warn("[ESP Itens] Falha ao carregar ItemDatabases.Loot:", lootDb)
        return
    end

    for chave, dados in pairs(lootDb) do
        if type(dados) == "table" and type(dados.Name) == "string" then
            local entrada = {
                Name = dados.Name,
                SellPrice = tonumber(dados.SellPrice) or 0
            }
            lootDatabaseItems[lootNormalizar(chave)] = entrada
            lootDatabaseItems[lootNormalizar(dados.Name)] = entrada
        end
    end
end

local function lootGerarAssinatura(modelo)
    if not modelo then return nil end
    local partes = {}

    -- Inclui o próprio objeto quando for uma peça, além dos descendentes.
    local objetos = modelo:GetDescendants()
    if modelo:IsA("BasePart") then
        table.insert(objetos, modelo)
    end

    for _, obj in ipairs(objetos) do
        if obj.Name ~= "Border" then
            if obj:IsA("MeshPart") then
                table.insert(partes, "M:" .. obj.MeshId .. "|" .. tostring(obj.Size))
            elseif obj:IsA("SpecialMesh") then
                table.insert(partes, "SM:" .. obj.MeshId .. "|" .. tostring(obj.Scale))
            elseif obj:IsA("BasePart") then
                table.insert(partes, "P:" .. obj.ClassName .. "|" .. tostring(obj.Size) .. "|" .. tostring(obj.Color))
            end
        end
    end

    if #partes == 0 then return nil end
    table.sort(partes)
    return table.concat(partes, ";")
end

local function lootFormatarNome(nomeBruto)
    local limpo = tostring(nomeBruto):gsub("_LOOT$", ""):gsub("_", " ")
    return (limpo:gsub("(%a)([%w']*)", function(primeira, resto)
        return primeira:upper() .. resto:lower()
    end))
end

local function lootCarregarAssinaturas()
    table.clear(lootAssinaturas)

    local assets = ReplicatedStorage:FindFirstChild("Assets")
    local gameFolder = assets and assets:FindFirstChild("Game")
    local lootFolder = gameFolder and gameFolder:FindFirstChild("Loot")
    if not lootFolder then
        warn("[ESP Itens] Assets.Game.Loot não foi encontrado; itens sem identificação serão ignorados.")
        return
    end

    for _, containerLoot in ipairs(lootFolder:GetChildren()) do
        local original = containerLoot:FindFirstChild("Loot") or containerLoot
        local assinatura = lootGerarAssinatura(original)
        if assinatura then
            lootAssinaturas[assinatura] = lootFormatarNome(containerLoot.Name)
        end
    end
end

local function lootObterModeloVisual(item)
    if not item then return nil end

    -- Estrutura comum: LootSpawns > item > Model.
    local modeloInterno = item:FindFirstChild("Model")
    if modeloInterno and (modeloInterno:IsA("Model") or modeloInterno:IsA("BasePart")) then
        return modeloInterno
    end

    -- Algumas versões do mapa colocam o próprio Model diretamente em LootSpawns.
    if item:IsA("Model") or item:IsA("BasePart") then
        return item
    end

    return nil
end

local function lootIdentificar(item, modeloVisual)
    modeloVisual = modeloVisual or lootObterModeloVisual(item)
    if not modeloVisual then return nil end

    local assinatura = lootGerarAssinatura(modeloVisual)
    if assinatura and lootAssinaturas[assinatura] then
        return lootAssinaturas[assinatura]
    end

    -- Só aceita fallback se o nome existir no banco de loot.
    local chaveSpawn = lootNormalizar(item.Name)
    local infoSpawn = lootDatabaseItems[chaveSpawn]
    if infoSpawn then
        return infoSpawn.Name
    end

    -- Nomes numéricos/objetos desconhecidos costumam ser pontos de spawn vazios.
    return nil
end

local function lootParteAdornee(modelo)
    if modelo:IsA("BasePart") then return modelo end
    if modelo:IsA("Model") then
        return modelo.PrimaryPart or modelo:FindFirstChildWhichIsA("BasePart", true)
    end
    return nil
end

local function lootAplicarESP(item)
    if not estados.espItensXP or not item or not item.Parent then return end

    local modeloVisual = lootObterModeloVisual(item)
    if not modeloVisual or lootESPData[modeloVisual] then return end

    local parte = lootParteAdornee(modeloVisual)
    if not parte then return end

    local nomeItem = lootIdentificar(item, modeloVisual)
    if not nomeItem then return end

    local chaveBusca = lootNormalizar(nomeItem)
    local info = lootDatabaseItems[chaveBusca]
    if not info then
        info = lootDatabaseItems[lootNormalizar(item.Name)]
    end

    -- Não desenha ESP para objetos desconhecidos ou sem preço válido.
    if not info or (tonumber(info.SellPrice) or 0) <= 0 then return end

    local valor = info.SellPrice
    local corBase = lootCoresPorValor[valor] or Color3.fromRGB(255, 255, 255)
    local nomeExibir = lootTraducoes[chaveBusca] or (info and info.Name) or nomeItem

    local highlight = Instance.new("Highlight")
    highlight.Name = "LootESP_Highlight"
    highlight.FillColor = corBase
    highlight.OutlineColor = corBase:Lerp(Color3.new(1, 1, 1), 0.6)
    highlight.FillTransparency = 0.5
    highlight.OutlineTransparency = 0
    highlight.Adornee = modeloVisual
    highlight.Parent = modeloVisual

    local billboard = Instance.new("BillboardGui")
    billboard.Name = "LootESP_Tag"
    billboard.Size = UDim2.new(0, 180, 0, 18)
    billboard.StudsOffset = Vector3.new(0, 1.6, 0)
    billboard.AlwaysOnTop = true
    billboard.LightInfluence = 0
    billboard.Adornee = parte
    billboard.Parent = modeloVisual

    local label = Instance.new("TextLabel")
    label.Name = "LootESP_Nome"
    label.Size = UDim2.new(1, 0, 1, 0)
    label.BackgroundTransparency = 1
    label.RichText = true
    label.TextStrokeTransparency = 0
    label.TextSize = 10
    label.TextScaled = false
    label.TextWrapped = false
    label.Font = Enum.Font.Gotham
    label.Parent = billboard

    local dados = {
        highlight = highlight,
        billboard = billboard,
        label = label,
        nome = nomeExibir,
        valor = valor,
        rainbow = (valor == 200)
    }
    lootESPData[modeloVisual] = dados

    local function atualizarTexto(corAtual)
        local r = math.clamp(math.floor(corAtual.R * 255 + 0.5), 0, 255)
        local g = math.clamp(math.floor(corAtual.G * 255 + 0.5), 0, 255)
        local b = math.clamp(math.floor(corAtual.B * 255 + 0.5), 0, 255)
        local hex = string.format("#%02X%02X%02X", r, g, b)
        label.Text = string.format(
            '<font color="%s">%s</font> <font color="#FFD700">$%d</font>',
            hex, nomeExibir, valor
        )
    end

    atualizarTexto(corBase)
end

local function lootRegistrarSpawn(item)
    if not item then return end

    local function verificar()
        if estados.espItensXP and item.Parent then
            lootAplicarESP(item)
        end
    end

    -- Dá tempo para o Model/peças serem adicionados ao item pelo jogo.
    task.defer(verificar)
    task.delay(0.2, verificar)

    table.insert(lootConexoes, item.ChildAdded:Connect(function()
        task.delay(0.12, verificar)
    end))
    table.insert(lootConexoes, item.DescendantAdded:Connect(function()
        task.delay(0.12, verificar)
    end))
end

local function lootRegistrarLootSpawns(lootSpawns)
    if not estados.espItensXP or not lootSpawns or lootPastasRegistradas[lootSpawns] then return end
    lootPastasRegistradas[lootSpawns] = true

    -- Não filtra por Folder: os itens podem ser Models diretamente dentro de LootSpawns.
    for _, item in ipairs(lootSpawns:GetChildren()) do
        lootRegistrarSpawn(item)
    end

    table.insert(lootConexoes, lootSpawns.ChildAdded:Connect(function(novoItem)
        task.defer(function()
            if estados.espItensXP then lootRegistrarSpawn(novoItem) end
        end)
    end))
end

local function iniciarESPItens()
    lootLimpar()
    lootCarregarDatabase()
    lootCarregarAssinaturas()

    for _, desc in ipairs(Workspace:GetDescendants()) do
        if desc.Name == "LootSpawns" and (desc:IsA("Folder") or desc:IsA("Model")) then
            lootRegistrarLootSpawns(desc)
        end
    end

    table.insert(lootConexoes, Workspace.DescendantAdded:Connect(function(desc)
        if estados.espItensXP and desc.Name == "LootSpawns" and (desc:IsA("Folder") or desc:IsA("Model")) then
            lootRegistrarLootSpawns(desc)
        end
    end))
end

local function updateESPItens()
    if not estados.espItensXP then
        lootLimpar()
        return
    end

    for modelo, dados in pairs(lootESPData) do
        if not modelo or not modelo.Parent or not modelo:IsDescendantOf(Workspace) then
            pcall(function()
                if dados.highlight then dados.highlight:Destroy() end
                if dados.billboard then dados.billboard:Destroy() end
            end)
            lootESPData[modelo] = nil
        elseif dados.rainbow and dados.highlight and dados.label then
            local cor = Color3.fromHSV((os.clock() * 0.5) % 1, 1, 1)
            dados.highlight.FillColor = cor
            dados.highlight.OutlineColor = cor:Lerp(Color3.new(1, 1, 1), 0.6)

            local r = math.floor(cor.R * 255 + 0.5)
            local g = math.floor(cor.G * 255 + 0.5)
            local b = math.floor(cor.B * 255 + 0.5)
            local hex = string.format("#%02X%02X%02X", r, g, b)
            dados.label.Text = string.format(
                '<font color="%s">%s</font> <font color="#FFD700">$%d</font>',
                hex, dados.nome, dados.valor
            )
        end
    end
end

task.spawn(function()
    while task.wait(0.15) do
        if estados.espItensXP then
            updateESPItens()
        elseif lootAtivoAnterior then
            updateESPItens()
        end
        lootAtivoAnterior = estados.espItensXP
    end
end)

createButton(visualPage, "ESP Itens", 240, function(on)
    estados.espItensXP = on
    if on then
        iniciarESPItens()
    else
        updateESPItens()
    end
end)

RunService.RenderStepped:Connect(function()
    if estados.brilho then
        Lighting.Brightness = 2
        Lighting.ClockTime = 14
        Lighting.GlobalShadows = false
        Lighting.FogEnd = 100000
    else
        Lighting.Brightness = 1
        Lighting.GlobalShadows = true
    end
end)

createButton(visualPage, "Brilho", 280, function(on)
    estados.brilho = on
end)

local TrapHighlights = {}
local RainbowHue = 0

local function updateTrapESP()
    if not estados.trapESP then
        for obj, hl in pairs(TrapHighlights) do
            pcall(function() hl:Destroy() end)
        end
        TrapHighlights = {}
        return
    end

    RainbowHue = (RainbowHue + 0.02) % 1
    local color = Color3.fromHSV(RainbowHue, 1, 1)

    for _, child in pairs(Workspace:GetDescendants()) do
        if (child:IsA("BasePart") or child:IsA("Model")) and child.Name:lower():find("trap") then
            if not TrapHighlights[child] then
                local hl = Instance.new("Highlight", child)
                hl.Name = randomString()
                hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
                TrapHighlights[child] = hl
            end
            TrapHighlights[child].FillColor = color
            TrapHighlights[child].OutlineColor = color
        end
    end
end

task.spawn(function()
    while true do
        if estados.trapESP then updateTrapESP() end
        task.wait(0.05)
    end
end)

createButton(visualPage, "Trap ESP Rainbow", 320, function(on)
    estados.trapESP = on
    if not on then
        for obj, hl in pairs(TrapHighlights) do pcall(function() hl:Destroy() end) end
        TrapHighlights = {}
    end
end)

-- ============================
-- ========= MOVIMENTO =========
-- ============================

RunService.RenderStepped:Connect(function()
    if estados.velocidade and Player.Character and Player.Character:FindFirstChildOfClass("Humanoid") then
        local humanoid = Player.Character:FindFirstChildOfClass("Humanoid")
        humanoid.WalkSpeed = estados.velocidadeValor
    end
end)

local speedContainer = Instance.new("Frame", movePage)
speedContainer.Name = randomString()
speedContainer.Size = UDim2.new(1, -10, 0, 35)
speedContainer.Position = UDim2.new(0, 5, 0, 0)
speedContainer.BackgroundTransparency = 1

local sToggle = Instance.new("TextButton", speedContainer)
sToggle.Name = randomString()
sToggle.Size = UDim2.new(0, 20, 0, 20)
sToggle.Position = UDim2.new(0, 5, 0.5, -10)
sToggle.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
sToggle.Text = ""
Instance.new("UICorner", sToggle).CornerRadius = UDim.new(0, 4)
local sCheck = Instance.new("Frame", sToggle)
sCheck.Name = randomString()
sCheck.Size = UDim2.new(0.6, 0, 0.6, 0)
sCheck.Position = UDim2.new(0.2, 0, 0.2, 0)
sCheck.BackgroundColor3 = Color3.fromRGB(0, 255, 120)
sCheck.Visible = false
Instance.new("UICorner", sCheck).CornerRadius = UDim.new(0, 2)

local speedBtn = Instance.new("TextButton", speedContainer)
speedBtn.Name = randomString()
speedBtn.Size = UDim2.new(1, -35, 1, 0)
speedBtn.Position = UDim2.new(0, 30, 0, 0)
speedBtn.BackgroundColor3 = Color3.fromRGB(25,25,25)
speedBtn.TextColor3 = Color3.fromRGB(255,255,255)
speedBtn.Font = Enum.Font.GothamBold
speedBtn.TextSize = 14
speedBtn.Text = "Velocidade"
speedBtn.TextXAlignment = Enum.TextXAlignment.Center
speedBtn.AutoButtonColor = false
Instance.new("UICorner", speedBtn).CornerRadius = UDim.new(0,8)
local speedStroke = Instance.new("UIStroke", speedBtn)
speedStroke.Name = randomString()
speedStroke.Thickness = 2
speedStroke.Color = Color3.fromRGB(0,0,0)

local speedInput = Instance.new("TextBox", speedBtn)
speedInput.Name = randomString()
speedInput.Size = UDim2.new(0, 60, 0, 25)
speedInput.Position = UDim2.new(1, -75, 0.5, -12)
speedInput.BackgroundColor3 = Color3.fromRGB(45, 45, 45)
speedInput.TextColor3 = Color3.fromRGB(255, 255, 255)
speedInput.Font = Enum.Font.GothamBold
speedInput.TextSize = 12
speedInput.Text = tostring(estados.velocidadeValor)
speedInput.PlaceholderText = "50"
speedInput.ClearTextOnFocus = false
Instance.new("UICorner", speedInput).CornerRadius = UDim.new(0, 6)

local sShortcut = nil
local ssStroke = nil

local function toggleSpeed()
    estados.velocidade = not estados.velocidade
    speedStroke.Color = estados.velocidade and Color3.fromRGB(0,255,120) or Color3.fromRGB(0,0,0)
    if ssStroke then ssStroke.Color = estados.velocidade and Color3.fromRGB(0,255,120) or Color3.fromRGB(0,0,0) end
    
    if not estados.velocidade and Player.Character and Player.Character:FindFirstChildOfClass("Humanoid") then
        Player.Character:FindFirstChildOfClass("Humanoid").WalkSpeed = 16
    end
end

speedBtn.MouseButton1Click:Connect(toggleSpeed)
speedInput.FocusLost:Connect(function()
    local num = tonumber(speedInput.Text)
    if num then
        if num < 16 then num = 16 end
        if num > 5000 then num = 5000 end
        estados.velocidadeValor = num
        speedInput.Text = tostring(num)
    else
        speedInput.Text = tostring(estados.velocidadeValor)
    end
end)

sToggle.MouseButton1Click:Connect(function()
    sCheck.Visible = not sCheck.Visible
    if sCheck.Visible then
        sShortcut = Instance.new("TextButton", ShortcutFrame)
        sShortcut.Name = randomString()
        sShortcut.Size = UDim2.new(0, 140, 0, 30)
        sShortcut.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
        sShortcut.BackgroundTransparency = 0.4
        sShortcut.TextColor3 = Color3.fromRGB(255, 255, 255)
        sShortcut.Font = Enum.Font.GothamBold
        sShortcut.TextSize = 12
        sShortcut.Text = "Velocidade"
        Instance.new("UICorner", sShortcut).CornerRadius = UDim.new(0, 6)
        ssStroke = Instance.new("UIStroke", sShortcut)
        ssStroke.Name = randomString()
        ssStroke.Thickness = 2
        ssStroke.Color = estados.velocidade and Color3.fromRGB(0, 255, 120) or Color3.fromRGB(0, 0, 0)
        makeShortcutDraggable(sShortcut, function() toggleSpeed() end)
    else
        if sShortcut then sShortcut:Destroy(); sShortcut = nil; ssStroke = nil end
    end
    ShortcutFrame.Size = UDim2.new(0, 150, 0, ShortcutLayout.AbsoluteContentSize.Y)
end)

-- ================= FUNÇÃO DE FLY CORRIGIDA =================
local flyContainer = Instance.new("Frame", movePage)
flyContainer.Name = randomString()
flyContainer.Size = UDim2.new(1, -10, 0, 35)
flyContainer.Position = UDim2.new(0, 5, 0, 40)
flyContainer.BackgroundTransparency = 1

local flyToggle = Instance.new("TextButton", flyContainer)
flyToggle.Name = randomString()
flyToggle.Size = UDim2.new(0, 20, 0, 20)
flyToggle.Position = UDim2.new(0, 5, 0.5, -10)
flyToggle.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
flyToggle.Text = ""
Instance.new("UICorner", flyToggle).CornerRadius = UDim.new(0, 4)
local flyCheck = Instance.new("Frame", flyToggle)
flyCheck.Name = randomString()
flyCheck.Size = UDim2.new(0.6, 0, 0.6, 0)
flyCheck.Position = UDim2.new(0.2, 0, 0.2, 0)
flyCheck.BackgroundColor3 = Color3.fromRGB(0, 255, 120)
flyCheck.Visible = false
Instance.new("UICorner", flyCheck).CornerRadius = UDim.new(0, 2)

local flyBtn = Instance.new("TextButton", flyContainer)
flyBtn.Name = randomString()
flyBtn.Size = UDim2.new(1, -35, 1, 0)
flyBtn.Position = UDim2.new(0, 30, 0, 0)
flyBtn.BackgroundColor3 = Color3.fromRGB(25,25,25)
flyBtn.TextColor3 = Color3.fromRGB(255,255,255)
flyBtn.Font = Enum.Font.GothamBold
flyBtn.TextSize = 14
flyBtn.Text = "Fly"
flyBtn.TextXAlignment = Enum.TextXAlignment.Center
flyBtn.AutoButtonColor = false
Instance.new("UICorner", flyBtn).CornerRadius = UDim.new(0,8)
local flyStroke = Instance.new("UIStroke", flyBtn)
flyStroke.Name = randomString()
flyStroke.Thickness = 2
flyStroke.Color = Color3.fromRGB(0,0,0)

local flyInput = Instance.new("TextBox", flyBtn)
flyInput.Name = randomString()
flyInput.Size = UDim2.new(0, 60, 0, 25)
flyInput.Position = UDim2.new(1, -75, 0.5, -12)
flyInput.BackgroundColor3 = Color3.fromRGB(45, 45, 45)
flyInput.TextColor3 = Color3.fromRGB(255, 255, 255)
flyInput.Font = Enum.Font.GothamBold
flyInput.TextSize = 12
flyInput.Text = tostring(estados.flySpeed)
flyInput.PlaceholderText = "50"
flyInput.ClearTextOnFocus = false
Instance.new("UICorner", flyInput).CornerRadius = UDim.new(0, 6)

local flyShortcut = nil
local fStroke = nil

local function disableFly()
    if flyActive then
        flyActive = false
        estados.fly = false
        
        if Player.Character and Player.Character:FindFirstChildOfClass("Humanoid") then
            local humanoid = Player.Character:FindFirstChildOfClass("Humanoid")
            humanoid:SetStateEnabled(Enum.HumanoidStateType.Climbing, true)
            humanoid:SetStateEnabled(Enum.HumanoidStateType.FallingDown, true)
            humanoid:SetStateEnabled(Enum.HumanoidStateType.Flying, true)
            humanoid:SetStateEnabled(Enum.HumanoidStateType.Freefall, true)
            humanoid:SetStateEnabled(Enum.HumanoidStateType.GettingUp, true)
            humanoid:SetStateEnabled(Enum.HumanoidStateType.Jumping, true)
            humanoid:SetStateEnabled(Enum.HumanoidStateType.Landed, true)
            humanoid:SetStateEnabled(Enum.HumanoidStateType.Physics, true)
            humanoid:SetStateEnabled(Enum.HumanoidStateType.PlatformStanding, true)
            humanoid:SetStateEnabled(Enum.HumanoidStateType.Ragdoll, true)
            humanoid:SetStateEnabled(Enum.HumanoidStateType.Running, true)
            humanoid:SetStateEnabled(Enum.HumanoidStateType.RunningNoPhysics, true)
            humanoid:SetStateEnabled(Enum.HumanoidStateType.Seated, true)
            humanoid:SetStateEnabled(Enum.HumanoidStateType.StrafingNoPhysics, true)
            humanoid:SetStateEnabled(Enum.HumanoidStateType.Swimming, true)
            humanoid:ChangeState(Enum.HumanoidStateType.RunningNoPhysics)
            humanoid.PlatformStand = false
        end
        
        if flyConnection then
            flyConnection:Disconnect()
            flyConnection = nil
        end
        if noclipFlyConnection then
            noclipFlyConnection:Disconnect()
            noclipFlyConnection = nil
        end
        
        if flyBG then
            pcall(function() flyBG:Destroy() end)
            flyBG = nil
        end
        if flyBV then
            pcall(function() flyBV:Destroy() end)
            flyBV = nil
        end
        
        if Player.Character then
            Player.Character.Animate.Disabled = false
        end
        
        flyStroke.Color = Color3.fromRGB(0,0,0)
        if fStroke then fStroke.Color = Color3.fromRGB(0,0,0) end
        
        if Player.Character then
            for _, part in pairs(Player.Character:GetDescendants()) do
                if part:IsA("BasePart") then
                    part.CanCollide = true
                end
            end
        end
    end
end

local function enableFly()
    if not Player.Character then return end
    
    if flyActive then
        disableFly()
        return
    end
    
    local char = Player.Character
    local humanoid = char:FindFirstChildOfClass("Humanoid")
    if not humanoid then return end
    
    flyActive = true
    estados.fly = true
    
    char.Animate.Disabled = true
    
    for _, track in pairs(humanoid:GetPlayingAnimationTracks()) do
        track:AdjustSpeed(0)
    end
    
    humanoid:SetStateEnabled(Enum.HumanoidStateType.Climbing, false)
    humanoid:SetStateEnabled(Enum.HumanoidStateType.FallingDown, false)
    humanoid:SetStateEnabled(Enum.HumanoidStateType.Flying, false)
    humanoid:SetStateEnabled(Enum.HumanoidStateType.Freefall, false)
    humanoid:SetStateEnabled(Enum.HumanoidStateType.GettingUp, false)
    humanoid:SetStateEnabled(Enum.HumanoidStateType.Jumping, false)
    humanoid:SetStateEnabled(Enum.HumanoidStateType.Landed, false)
    humanoid:SetStateEnabled(Enum.HumanoidStateType.Physics, false)
    humanoid:SetStateEnabled(Enum.HumanoidStateType.PlatformStanding, false)
    humanoid:SetStateEnabled(Enum.HumanoidStateType.Ragdoll, false)
    humanoid:SetStateEnabled(Enum.HumanoidStateType.Running, false)
    humanoid:SetStateEnabled(Enum.HumanoidStateType.RunningNoPhysics, false)
    humanoid:SetStateEnabled(Enum.HumanoidStateType.Seated, false)
    humanoid:SetStateEnabled(Enum.HumanoidStateType.StrafingNoPhysics, false)
    humanoid:SetStateEnabled(Enum.HumanoidStateType.Swimming, false)
    humanoid:ChangeState(Enum.HumanoidStateType.Swimming)
    
    humanoid.PlatformStand = true
    
    flyTorso = char:FindFirstChild("Torso") or char:FindFirstChild("UpperTorso")
    if not flyTorso then 
        disableFly()
        return 
    end
    
    flyBG = Instance.new("BodyGyro", flyTorso)
    flyBG.P = 9e4
    flyBG.maxTorque = Vector3.new(9e9, 9e9, 9e9)
    flyBG.cframe = flyTorso.CFrame
    
    flyBV = Instance.new("BodyVelocity", flyTorso)
    flyBV.velocity = Vector3.new(0, 0.1, 0)
    flyBV.maxForce = Vector3.new(9e9, 9e9, 9e9)
    
    noclipFlyConnection = RunService.Stepped:Connect(function()
        if char and flyActive then
            for _, part in pairs(char:GetDescendants()) do
                if part:IsA("BasePart") then
                    part.CanCollide = false
                end
            end
        end
    end)
    
    flyConnection = RunService.RenderStepped:Connect(function()
        if not flyActive or not char or not humanoid or humanoid.Health <= 0 then
            disableFly()
            return
        end
        
        if not flyBV or not flyBG or not flyTorso or not flyTorso.Parent then
            disableFly()
            return
        end
        
        local moveDirection = humanoid.MoveDirection
        if moveDirection.Magnitude > 0 then
            flyBV.velocity = moveDirection * estados.flySpeed
        else
            flyBV.velocity = Vector3.new(0, 0, 0)
        end
        
        if moveDirection.Magnitude > 0 then
            flyBG.cframe = CFrame.new(flyTorso.Position, flyTorso.Position + moveDirection)
        else
            flyBG.cframe = CFrame.new(flyTorso.Position, flyTorso.Position + Camera.CFrame.LookVector)
        end
    end)
    
    flyStroke.Color = Color3.fromRGB(0,255,120)
    if fStroke then fStroke.Color = Color3.fromRGB(0,255,120) end
end

local function toggleFly()
    if flyActive then
        disableFly()
    else
        enableFly()
    end
end

flyBtn.MouseButton1Click:Connect(toggleFly)

flyInput.FocusLost:Connect(function()
    local num = tonumber(flyInput.Text)
    if num then
        if num < 1 then num = 1 end
        if num > 5000 then num = 5000 end
        estados.flySpeed = num
        flyInput.Text = tostring(num)
    else
        flyInput.Text = tostring(estados.flySpeed)
    end
end)

flyToggle.MouseButton1Click:Connect(function()
    flyCheck.Visible = not flyCheck.Visible
    if flyCheck.Visible then
        flyShortcut = Instance.new("TextButton", ShortcutFrame)
        flyShortcut.Name = randomString()
        flyShortcut.Size = UDim2.new(0, 140, 0, 30)
        flyShortcut.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
        flyShortcut.BackgroundTransparency = 0.4
        flyShortcut.TextColor3 = Color3.fromRGB(255, 255, 255)
        flyShortcut.Font = Enum.Font.GothamBold
        flyShortcut.TextSize = 12
        flyShortcut.Text = "Fly"
        Instance.new("UICorner", flyShortcut).CornerRadius = UDim.new(0, 6)
        fStroke = Instance.new("UIStroke", flyShortcut)
        fStroke.Name = randomString()
        fStroke.Thickness = 2
        fStroke.Color = flyActive and Color3.fromRGB(0, 255, 120) or Color3.fromRGB(0, 0, 0)
        makeShortcutDraggable(flyShortcut, function() toggleFly() end)
    else
        if flyShortcut then flyShortcut:Destroy(); flyShortcut = nil; fStroke = nil end
    end
    ShortcutFrame.Size = UDim2.new(0, 150, 0, ShortcutLayout.AbsoluteContentSize.Y)
end)

UIS.JumpRequest:Connect(function()
    if estados.puloInfinito and Player.Character then
        local humanoid = Player.Character:FindFirstChildOfClass("Humanoid")
        if humanoid then
            humanoid:ChangeState(Enum.HumanoidStateType.Jumping)
        end
    end
end)
createButton(movePage, "Pulo Infinito", 80, function(on)
    estados.puloInfinito = on
end)

-- ================= NOCLIP CORRIGIDO (SEM TRAVAR NAS ESCADAS, JANELAS E PORTAS) =================
local noclipConnection = nil
local noclipStateConn = nil

createButton(movePage, "Noclip", 120, function(on)
    estados.noclip = on
    
    if estados.noclip then
        if noclipConnection then noclipConnection:Disconnect() end
        if noclipStateConn then noclipStateConn:Disconnect() end
        
        -- Usa Stepped em vez de Heartbeat (roda ANTES da física, não deixa travar)
        noclipConnection = RunService.Stepped:Connect(function()
            if Player.Character then
                for _, part in pairs(Player.Character:GetDescendants()) do
                    if part:IsA("BasePart") then
                        part.CanCollide = false
                    end
                end
            end
        end)
        
        -- Impede o estado de escalada (para não travar em escadas e janelas)
        noclipStateConn = RunService.Heartbeat:Connect(function()
            if Player.Character then
                local hum = Player.Character:FindFirstChildOfClass("Humanoid")
                if hum then
                    hum:SetStateEnabled(Enum.HumanoidStateType.Climbing, false)
                    hum:SetStateEnabled(Enum.HumanoidStateType.Ragdoll, false)
                    if hum:GetState() == Enum.HumanoidStateType.Climbing then
                        hum:ChangeState(Enum.HumanoidStateType.Running)
                    end
                end
            end
        end)
        
        if Player.Character then
            local hum = Player.Character:FindFirstChildOfClass("Humanoid")
            if hum then
                hum:SetStateEnabled(Enum.HumanoidStateType.Climbing, false)
                hum:SetStateEnabled(Enum.HumanoidStateType.Ragdoll, false)
            end
        end
        
    else
        if noclipConnection then
            noclipConnection:Disconnect()
            noclipConnection = nil
        end
        if noclipStateConn then
            noclipStateConn:Disconnect()
            noclipStateConn = nil
        end
        
        if Player.Character then
            local hum = Player.Character:FindFirstChildOfClass("Humanoid")
            if hum then
                hum:SetStateEnabled(Enum.HumanoidStateType.Climbing, true)
                hum:SetStateEnabled(Enum.HumanoidStateType.Ragdoll, true)
            end
            for _, part in pairs(Player.Character:GetDescendants()) do
                if part:IsA("BasePart") then
                    part.CanCollide = true
                end
            end
        end
    end
end)

local isDowned = false
local jumpPressed = false
local jumpPressTime = 0
local jumpInputWindow = 0.25
local character, humanoid, animator, animationTrack
local oldPower
local hasDoubleJumped = false
local canDoubleJump = false
local timeBetweenJumps = 0.2
local doubleJumpMultiplier = 2
local stateConnection

local animation = ReplicatedStorage:WaitForChild("Assets"):WaitForChild("Animations"):WaitForChild("front_flip")

local function stopAnimation()
	if animationTrack and animationTrack.IsPlaying then
		animationTrack:Stop(0)
	end
end

local function checkDowned()
	if not humanoid then return false end
	if humanoid.PlatformStand then return true end
	if humanoid.Sit then return true end
	local state = humanoid:GetState()
	if state == Enum.HumanoidStateType.Physics or state == Enum.HumanoidStateType.Ragdoll then
		return true
	end
	return false
end

local function onJumpRequest()
	if not estados.doubleJump or not humanoid then return end
	if checkDowned() then return end

	jumpPressed = true
	jumpPressTime = tick()

	if canDoubleJump and not hasDoubleJumped and (tick() - jumpPressTime) <= jumpInputWindow then
		hasDoubleJumped = true
		humanoid.JumpPower = oldPower * doubleJumpMultiplier
		humanoid:ChangeState(Enum.HumanoidStateType.Jumping)

		if animationTrack and not checkDowned() then
			animationTrack:Play()
		end

		task.wait(0.1)
		humanoid.JumpPower = oldPower
	end
end

local function setupDoubleJump(char)
	if stateConnection then
		stateConnection:Disconnect()
	end
	character = char
	humanoid = char:WaitForChild("Humanoid")
	animator = humanoid:WaitForChild("Animator")
	oldPower = humanoid.JumpPower
	hasDoubleJumped = false
	canDoubleJump = false
	jumpPressed = false
	animationTrack = animator:LoadAnimation(animation)

	stateConnection = humanoid.StateChanged:Connect(function(_, newState)
		if checkDowned() then
			isDowned = true
			canDoubleJump = false
			hasDoubleJumped = false
			stopAnimation()
			return
		else
			isDowned = false
		end

		if newState == Enum.HumanoidStateType.Landed then
			canDoubleJump = false
			hasDoubleJumped = false
			humanoid.JumpPower = oldPower
			jumpPressed = false
		elseif newState == Enum.HumanoidStateType.Freefall then
			task.wait(timeBetweenJumps)
			if jumpPressed and (tick() - jumpPressTime) <= jumpInputWindow then
				canDoubleJump = true
			end
		end
	end)
end

if Player.Character then setupDoubleJump(Player.Character) end
Player.CharacterAdded:Connect(setupDoubleJump)
UIS.JumpRequest:Connect(onJumpRequest)

createButton(movePage, "Double Jump", 160, function(on)
	estados.doubleJump = on
end)

-- ============================
-- ========== TELEPORTE ==========
-- ============================

local PRE_TP_POSITION = nil
local currentDownedModel = nil
local lastTpTime = 0
local tpCooldown = 3

local function isLobby()
    local success, placeInfo = pcall(function()
        return MarketplaceService:GetProductInfo(game.PlaceId)
    end)
    if success then
        local placeName = placeInfo.Name:lower()
        local lobbyNames = {"lobby", "hub", "menu", "waiting", "intermission", "spawn"}
        for _, name in pairs(lobbyNames) do
            if placeName:find(name) then return true end
        end
    end
    return #Players:GetPlayers() < 4
end

local function killerIsFar(model)
    if not model or not model.PrimaryPart then return false end
    local downedPos = model.PrimaryPart.Position
    local killerDist = math.huge
    for _, plr in pairs(Players:GetPlayers()) do
        if plr ~= Player and plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") and ehKiller(plr) then
            local dist = (plr.Character.HumanoidRootPart.Position - downedPos).Magnitude
            killerDist = math.min(killerDist, dist)
        end
    end
    return killerDist > 40
end

local function teleportToDowned(model)
    local currentTime = tick()
    if currentTime - lastTpTime < tpCooldown then return end
    local hrp = Player.Character and Player.Character:FindFirstChild("HumanoidRootPart")
    if model and model.PrimaryPart and model.Parent and hrp then
        PRE_TP_POSITION = hrp.Position
        hrp.CFrame = CFrame.new(model.PrimaryPart.Position + Vector3.new(0, 5, 0))
        currentDownedModel = model
        lastTpTime = currentTime
    end
end

local function returnToPreTpPosition()
    local hrp = Player.Character and Player.Character:FindFirstChild("HumanoidRootPart")
    if PRE_TP_POSITION and hrp then
        hrp.CFrame = CFrame.new(PRE_TP_POSITION)
    end
    PRE_TP_POSITION = nil
    currentDownedModel = nil
end

local function findActiveDownedPlayers()
    for _, obj in pairs(Workspace:GetDescendants()) do
        if obj:IsA("Model") and obj:GetAttribute("Type") == "DownedPlayer" and obj.PrimaryPart and obj.Parent then
            if obj ~= Player.Character and not obj:IsDescendantOf(Player.Character) then
                return obj
            end
        end
    end
    return nil
end

RunService.Heartbeat:Connect(function()
    if not estados.autoReviver or isLobby() then return end
    if currentDownedModel and not currentDownedModel.Parent then
        returnToPreTpPosition()
        return
    end
    if not currentDownedModel then
        local downedPlayer = findActiveDownedPlayers()
        if downedPlayer and killerIsFar(downedPlayer) then
            teleportToDowned(downedPlayer)
        end
    end
end)

createButton(tpPage, "Auto Reviver TP", 0, function(on)
    estados.autoReviver = on
    if not on then PRE_TP_POSITION = nil; currentDownedModel = nil end
end)

local hasTeleportedEscapar = false
local autoEscaparNoclipConn = nil

local function isInLobbyTeam()
    local lobbyTeam = Teams:FindFirstChild("Lobby")
    return lobbyTeam and Player.Team == lobbyTeam
end

local function startAutoEscaparNoclip()
    if autoEscaparNoclipConn then autoEscaparNoclipConn:Disconnect() end
    autoEscaparNoclipConn = RunService.Stepped:Connect(function()
        if Player.Character then
            for _, part in pairs(Player.Character:GetDescendants()) do
                if part:IsA("BasePart") then part.CanCollide = false end
            end
        end
    end)
end

local function stopAutoEscaparNoclip()
    if autoEscaparNoclipConn then autoEscaparNoclipConn:Disconnect(); autoEscaparNoclipConn = nil end
end

local function checkExitDetected()
    for _, obj in pairs(Workspace:GetDescendants()) do
        if obj:GetAttribute("Type") == "Exit" then return true end
    end
    return false
end

local function findNearestBouncer()
    if not Player.Character or not Player.Character:FindFirstChild("HumanoidRootPart") then return nil end
    local HRP = Player.Character.HumanoidRootPart
    local nearest = nil
    local shortest = math.huge
    for _, obj in pairs(Workspace:GetDescendants()) do
        if obj.Name:lower():find("bouncer") then
            local part = obj:IsA("BasePart") and obj or obj:FindFirstChildWhichIsA("BasePart")
            if part then
                local dist = (part.Position - HRP.Position).Magnitude
                if dist < shortest then shortest = dist; nearest = part end
            end
        end
    end
    return nearest
end

local function teleportToBouncer(targetPart)
    if hasTeleportedEscapar or isInLobbyTeam() then return end
    local HRP = Player.Character and Player.Character:FindFirstChild("HumanoidRootPart")
    if not HRP then return end
    startAutoEscaparNoclip()
    local pos = targetPart.Position - (targetPart.CFrame.LookVector * 6)
    local tween = TweenService:Create(HRP, TweenInfo.new(0.5), {CFrame = CFrame.new(pos)})
    tween.Completed:Connect(function() stopAutoEscaparNoclip() end)
    tween:Play()
    hasTeleportedEscapar = true
end

Player.CharacterAdded:Connect(function()
    hasTeleportedEscapar = false
end)

Player:GetPropertyChangedSignal("Team"):Connect(function()
    hasTeleportedEscapar = false
end)

task.spawn(function()
    local lastExitState = false
    while true do
        local exitDetected = checkExitDetected()
        if exitDetected and not lastExitState then
            hasTeleportedEscapar = false
        end
        lastExitState = exitDetected

        if estados.autoEscapar and exitDetected and not hasTeleportedEscapar then
            local nearest = findNearestBouncer()
            if nearest then teleportToBouncer(nearest) end
        end
        task.wait(0.1)
    end
end)

createButton(tpPage, "Auto Escapar", 40, function(on)
    estados.autoEscapar = on
    if not on then hasTeleportedEscapar = false end
end)

local originalPropsPerChar = {}
local function saveOriginalState(char)
    if originalPropsPerChar[char] then return end
    local hrp = char:FindFirstChild("HumanoidRootPart")
    if hrp then
        originalPropsPerChar[char] = {hrp = {Transparency=hrp.Transparency, CanCollide=hrp.CanCollide, Anchored=hrp.Anchored, CFrame=hrp.CFrame}, parts = {}}
        for _, obj in ipairs(char:GetDescendants()) do
            if obj:IsA("BasePart") and obj ~= hrp then originalPropsPerChar[char].parts[obj] = {Transparency=obj.Transparency, CanCollide=obj.CanCollide} end
            if obj:IsA("Accessory") and obj:FindFirstChild("Handle") then originalPropsPerChar[char].parts[obj.Handle] = {Transparency=obj.Handle.Transparency, CanCollide=obj.Handle.CanCollide} end
        end
    end
end
local function applyInvisibility(char)
    local hrp = char:FindFirstChild("HumanoidRootPart")
    if not hrp then return end
    saveOriginalState(char)
    pcall(function() hrp.Transparency = 1; hrp.CanCollide = true; hrp.Anchored = false end)
    for _, obj in ipairs(char:GetDescendants()) do
        if obj:IsA("BasePart") and obj ~= hrp then pcall(function() obj.Transparency=1; obj.CanCollide=false end) end
        if obj:IsA("Accessory") and obj:FindFirstChild("Handle") then pcall(function() obj.Handle.Transparency=1; obj.Handle.CanCollide=false end) end
    end
end
local function restoreVisibility(char)
    local hrp = char:FindFirstChild("HumanoidRootPart")
    local props = originalPropsPerChar[char]
    if hrp and props then hrp.Transparency = props.hrp.Transparency; hrp.CanCollide = props.hrp.CanCollide; hrp.Anchored = false end
    for _, obj in ipairs(char:GetDescendants()) do
        if obj:IsA("BasePart") and props and props.parts[obj] then obj.Transparency = props.parts[obj].Transparency; obj.CanCollide = props.parts[obj].CanCollide end
        if obj:IsA("Accessory") and obj:FindFirstChild("Handle") and props and props.parts[obj.Handle] then obj.Handle.Transparency = props.parts[obj.Handle].Transparency; obj.Handle.CanCollide = props.parts[obj.Handle].CanCollide end
    end
end
local function getAllBorders()
    local out = {}
    for _, inst in ipairs(Workspace:GetDescendants()) do
        if (inst:IsA("BasePart") or inst:IsA("UnionOperation")) and inst.Name:lower():find("border") then table.insert(out, inst) end
        if inst:IsA("Model") and inst.Name:lower():find("border") then for _, child in ipairs(inst:GetDescendants()) do if child:IsA("BasePart") or child:IsA("UnionOperation") then table.insert(out, child) end end end
    end
    return out
end
local function teleportBorders()
    local char = Player.Character or Player.CharacterAdded:Wait()
    local hrp = char:FindFirstChild("HumanoidRootPart")
    local humanoid = char:FindFirstChildOfClass("Humanoid")
    if not hrp then return end
    local originalPos = hrp.CFrame
    applyInvisibility(char)
    if humanoid then humanoid.PlatformStand = true end
    local borders = getAllBorders()
    for _, b in ipairs(borders) do if not hrp.Parent then break end; hrp.CFrame = b.CFrame; task.wait(0.05) end
    hrp.CFrame = originalPos
    restoreVisibility(char)
    if humanoid then humanoid.PlatformStand = false end
end

local tpItensContainer = Instance.new("Frame", tpPage)
tpItensContainer.Name = randomString()
tpItensContainer.Size = UDim2.new(1, -10, 0, 35)
tpItensContainer.Position = UDim2.new(0, 5, 0, 80)
tpItensContainer.BackgroundTransparency = 1

local tpItensToggle = Instance.new("TextButton", tpItensContainer)
tpItensToggle.Name = randomString()
tpItensToggle.Size = UDim2.new(0, 20, 0, 20)
tpItensToggle.Position = UDim2.new(0, 5, 0.5, -10)
tpItensToggle.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
tpItensToggle.Text = ""
Instance.new("UICorner", tpItensToggle).CornerRadius = UDim.new(0, 4)
local tpItensCheck = Instance.new("Frame", tpItensToggle)
tpItensCheck.Name = randomString()
tpItensCheck.Size = UDim2.new(0.6, 0, 0.6, 0)
tpItensCheck.Position = UDim2.new(0.2, 0, 0.2, 0)
tpItensCheck.BackgroundColor3 = Color3.fromRGB(0, 255, 120)
tpItensCheck.Visible = false
Instance.new("UICorner", tpItensCheck).CornerRadius = UDim.new(0, 2)

local tpItensBtn = Instance.new("TextButton", tpItensContainer)
tpItensBtn.Name = randomString()
tpItensBtn.Size = UDim2.new(1, -35, 1, 0)
tpItensBtn.Position = UDim2.new(0, 30, 0, 0)
tpItensBtn.BackgroundColor3 = Color3.fromRGB(25,25,25)
tpItensBtn.TextColor3 = Color3.fromRGB(255,255,255)
tpItensBtn.Font = Enum.Font.GothamBold
tpItensBtn.TextSize = 14
tpItensBtn.Text = "Teleporte Itens"
tpItensBtn.AutoButtonColor = false
Instance.new("UICorner", tpItensBtn).CornerRadius = UDim.new(0,8)
local tpItensStroke = Instance.new("UIStroke", tpItensBtn)
tpItensStroke.Name = randomString()
tpItensStroke.Thickness = 2
tpItensStroke.Color = Color3.fromRGB(0,0,0)

local tpItensShortcut = nil
local tpsStroke = nil

local function runTeleportItens()
    tpItensStroke.Color = Color3.fromRGB(0,255,120)
    if tpsStroke then tpsStroke.Color = Color3.fromRGB(0,255,120) end
    teleportBorders()
    tpItensStroke.Color = Color3.fromRGB(0,0,0)
    if tpsStroke then tpsStroke.Color = Color3.fromRGB(0,0,0) end
end

tpItensBtn.MouseButton1Click:Connect(runTeleportItens)

tpItensToggle.MouseButton1Click:Connect(function()
    tpItensCheck.Visible = not tpItensCheck.Visible
    if tpItensCheck.Visible then
        tpItensShortcut = Instance.new("TextButton", ShortcutFrame)
        tpItensShortcut.Name = randomString()
        tpItensShortcut.Size = UDim2.new(0, 140, 0, 30)
        tpItensShortcut.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
        tpItensShortcut.BackgroundTransparency = 0.4
        tpItensShortcut.TextColor3 = Color3.fromRGB(255, 255, 255)
        tpItensShortcut.Font = Enum.Font.GothamBold
        tpItensShortcut.TextSize = 12
        tpItensShortcut.Text = "Teleporte Itens"
        Instance.new("UICorner", tpItensShortcut).CornerRadius = UDim.new(0, 6)
        tpsStroke = Instance.new("UIStroke", tpItensShortcut)
        tpsStroke.Name = randomString()
        tpsStroke.Thickness = 2
        tpsStroke.Color = Color3.fromRGB(0, 0, 0)
        
        makeShortcutDraggable(tpItensShortcut, function() runTeleportItens() end)
        
    else
        if tpItensShortcut then tpItensShortcut:Destroy(); tpItensShortcut = nil; tpsStroke = nil end
    end
    ShortcutFrame.Size = UDim2.new(0, 150, 0, ShortcutLayout.AbsoluteContentSize.Y)
end)

local teleportPlayersList = {}
local teleportPlayerIndex = 1
local function atualizarJogadoresParaTeleporte()
    teleportPlayersList = {}
    for _, plr in ipairs(Players:GetPlayers()) do if plr ~= Player and plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then table.insert(teleportPlayersList, plr) end end
end
RunService.RenderStepped:Connect(function()
    if estados.teleportJogadores and Player.Character then
        local HRP = Player.Character:FindFirstChild("HumanoidRootPart")
        if HRP then
            if #teleportPlayersList == 0 then atualizarJogadoresParaTeleporte() end
            local alvo = teleportPlayersList[teleportPlayerIndex]
            if alvo and alvo.Character and alvo.Character:FindFirstChild("HumanoidRootPart") then
                HRP.CFrame = alvo.Character.HumanoidRootPart.CFrame + Vector3.new(0, 3, 0)
                teleportPlayerIndex = teleportPlayerIndex + 1
                if teleportPlayerIndex > #teleportPlayersList then teleportPlayerIndex = 1 end
            else atualizarJogadoresParaTeleporte() end
        end
    end
end)
createButton(tpPage, "Teleporte Jogadores", 120, function(on) estados.teleportJogadores = on end)

-- ================= CONFIGURAÇÃO (REMOVER TEXTURAS COM PROTEÇÃO DO PERSONAGEM) =================
local estadosConfig = { removerTexturas = false }
task.spawn(function()
    while true do
        if estadosConfig.removerTexturas then
            for _, obj in pairs(Workspace:GetDescendants()) do
                if not obj:IsDescendantOf(Player.Character) then
                    if obj:IsA("BasePart") then 
                        obj.Material = Enum.Material.SmoothPlastic 
                        obj.Reflectance = 0 
                    end
                    if obj:IsA("Texture") or obj:IsA("Decal") then 
                        obj:Destroy() 
                    end
                end
            end
            Lighting.GlobalShadows = false
            Lighting.FogEnd = 9e9
            Lighting.Brightness = 1
            Lighting.EnvironmentDiffuseScale = 0
            Lighting.EnvironmentSpecularScale = 0
        end
        task.wait(1)
    end
end)

createButton(configPage, "Remover Texturas", 0, function(on)
    estadosConfig.removerTexturas = on
end)

-- Reaplica as configurações ao morrer/respawnar
Player.CharacterAdded:Connect(function(newChar)
    task.wait(1) -- Aguarda o personagem carregar
    if estados.noclip and newChar then
        local hum = newChar:FindFirstChildOfClass("Humanoid")
        if hum then
            hum:SetStateEnabled(Enum.HumanoidStateType.Climbing, false)
            hum:SetStateEnabled(Enum.HumanoidStateType.Ragdoll, false)
        end
    end
    if flyActive then
        disableFly()
    end
end)

print("✅ Kira Hub Carregado com Sucesso e Noclip Corrigido!")
