-- gatuno-hub (LocalScript)
-- Coloque dentro de StarterPlayerScripts ou StarterGui

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local LocalPlayer = Players.LocalPlayer

-- GUI principal
local screenGui = Instance.new("ScreenGui", LocalPlayer:WaitForChild("PlayerGui"))
screenGui.Name = "GatunoHub"

local main = Instance.new("Frame", screenGui)
main.Size = UDim2.new(0, 500, 0, 400) -- altura aumentada
main.Position = UDim2.new(0.5, -250, 0.5, -200)
main.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
main.Active = true
main.Draggable = true

local corner = Instance.new("UICorner", main)
corner.CornerRadius = UDim.new(0, 12)

-- Título
local title = Instance.new("TextLabel", main)
title.Size = UDim2.new(1, 0, 0, 40)
title.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
title.Text = "🐱 gatuno-hub"
title.Font = Enum.Font.GothamBold
title.TextSize = 20
title.TextColor3 = Color3.fromRGB(255, 255, 255)

local titleCorner = Instance.new("UICorner", title)
titleCorner.CornerRadius = UDim.new(0, 12)

-- Botão minimizar
local minimizeBtn = Instance.new("TextButton", title)
minimizeBtn.Size = UDim2.new(0, 40, 0, 40)
minimizeBtn.Position = UDim2.new(1, -40, 0, 0)
minimizeBtn.Text = "-"
minimizeBtn.Font = Enum.Font.GothamBold
minimizeBtn.TextSize = 22
minimizeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
minimizeBtn.BackgroundTransparency = 1

-- Container
local container = Instance.new("Frame", main)
container.Size = UDim2.new(1, 0, 1, -40)
container.Position = UDim2.new(0, 0, 0, 40)
container.BackgroundTransparency = 1

-- Lista de jogadores
local playerList = Instance.new("ScrollingFrame", container)
playerList.Size = UDim2.new(0, 200, 1, -10)
playerList.Position = UDim2.new(0, 5, 0, 5)
playerList.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
playerList.BorderSizePixel = 0
playerList.ScrollBarThickness = 6
playerList.CanvasSize = UDim2.new(0, 0, 0, 0)

Instance.new("UICorner", playerList).CornerRadius = UDim.new(0, 8)

local listLayout = Instance.new("UIListLayout", playerList)
listLayout.Padding = UDim.new(0, 4)

-- Atualiza CanvasSize automaticamente
listLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
    playerList.CanvasSize = UDim2.new(0, 0, 0, listLayout.AbsoluteContentSize.Y + 10)
end)

-- Botões de ação
local actionFrame = Instance.new("Frame", container)
actionFrame.Size = UDim2.new(1, -215, 1, -10)
actionFrame.Position = UDim2.new(0, 210, 0, 5)
actionFrame.BackgroundTransparency = 1

local function createButton(text, yPos)
    local btn = Instance.new("TextButton", actionFrame)
    btn.Size = UDim2.new(1, -10, 0, 40)
    btn.Position = UDim2.new(0, 5, 0, yPos)
    btn.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
    btn.Text = text
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 16
    btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 8)
    return btn
end

local tpBtn = createButton("TP para Jogador", 0)
local spectateBtn = createButton("Spectar Jogador", 50)
local flyBtn = createButton("Fly", 100)
local jumpBtn = createButton("Pulo Infinito", 150)
local noclipBtn = createButton("No-clip", 200)
local espBtn = createButton("ESP Jogadores", 250)
local speedBtn = createButton("Alterar Velocidade", 300)

-- Caixa de texto para velocidade
local speedBox = Instance.new("TextBox", actionFrame)
speedBox.Size = UDim2.new(1, -10, 0, 35)
speedBox.Position = UDim2.new(0, 5, 0, 345)
speedBox.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
speedBox.PlaceholderText = "Digite a velocidade e pressione Enter"
speedBox.Font = Enum.Font.Gotham
speedBox.TextSize = 14
speedBox.TextColor3 = Color3.fromRGB(255, 255, 255)
speedBox.ClearTextOnFocus = true
Instance.new("UICorner", speedBox).CornerRadius = UDim.new(0, 8)
speedBox.Visible = false

-- Variáveis
local selectedPlayer = nil
local spectating = false
local flying = false
local noclip = false
local infJump = false
local espEnabled = false
local bodyVel = nil

-- Atualizar lista de jogadores
local function refreshPlayers()
    for _, child in ipairs(playerList:GetChildren()) do
        if child:IsA("TextButton") then child:Destroy() end
    end
    for _, plr in ipairs(Players:GetPlayers()) do
        local btn = Instance.new("TextButton", playerList)
        btn.Size = UDim2.new(1, -10, 0, 30)
        btn.BackgroundColor3 = Color3.fromRGB(45, 45, 45)
        btn.Text = plr.Name
        btn.Font = Enum.Font.Gotham
        btn.TextSize = 14
        btn.TextColor3 = Color3.fromRGB(255, 255, 255)
        Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 6)

        btn.MouseButton1Click:Connect(function()
            selectedPlayer = plr
            for _, b in ipairs(playerList:GetChildren()) do
                if b:IsA("TextButton") then
                    b.BackgroundColor3 = Color3.fromRGB(45, 45, 45)
                end
            end
            btn.BackgroundColor3 = Color3.fromRGB(80, 80, 150)
        end)
    end
end
refreshPlayers()
Players.PlayerAdded:Connect(refreshPlayers)
Players.PlayerRemoving:Connect(refreshPlayers)

-- TP
tpBtn.MouseButton1Click:Connect(function()
    if selectedPlayer and selectedPlayer.Character and LocalPlayer.Character then
        LocalPlayer.Character:MoveTo(selectedPlayer.Character.HumanoidRootPart.Position + Vector3.new(0, 3, 0))
    end
end)

-- Spectate
spectateBtn.MouseButton1Click:Connect(function()
    if selectedPlayer and selectedPlayer.Character then
        local cam = workspace.CurrentCamera
        if not spectating then
            cam.CameraSubject = selectedPlayer.Character:FindFirstChildWhichIsA("Humanoid")
            spectating = true
            spectateBtn.Text = "Parar Spectate"
        else
            cam.CameraSubject = LocalPlayer.Character:FindFirstChildWhichIsA("Humanoid")
            spectating = false
            spectateBtn.Text = "Spectar Jogador"
        end
    end
end)

-- Fly
flyBtn.MouseButton1Click:Connect(function()
    flying = not flying
    flyBtn.Text = flying and "Fly (ON)" or "Fly"
    if flying then
        local char = LocalPlayer.Character
        local hrp = char and char:FindFirstChild("HumanoidRootPart")
        bodyVel = Instance.new("BodyVelocity")
        bodyVel.MaxForce = Vector3.new(1e5, 1e5, 1e5)
        bodyVel.Velocity = Vector3.new()
        bodyVel.Parent = hrp

        RunService.RenderStepped:Connect(function()
            if flying and hrp then
                local dir = Vector3.new()
                if UserInputService:IsKeyDown(Enum.KeyCode.W) then dir = dir + (workspace.CurrentCamera.CFrame.LookVector) end
                if UserInputService:IsKeyDown(Enum.KeyCode.S) then dir = dir - (workspace.CurrentCamera.CFrame.LookVector) end
                if UserInputService:IsKeyDown(Enum.KeyCode.A) then dir = dir - (workspace.CurrentCamera.CFrame.RightVector) end
                if UserInputService:IsKeyDown(Enum.KeyCode.D) then dir = dir + (workspace.CurrentCamera.CFrame.RightVector) end
                if UserInputService:IsKeyDown(Enum.KeyCode.Space) then dir = dir + Vector3.new(0,1,0) end
                if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then dir = dir - Vector3.new(0,1,0) end
                bodyVel.Velocity = dir * 50
            elseif bodyVel then
                bodyVel.Velocity = Vector3.new()
            end
        end)
    elseif bodyVel then
        bodyVel:Destroy()
    end
end)

-- Pulo Infinito
UserInputService.JumpRequest:Connect(function()
    if infJump and LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Humanoid") then
        LocalPlayer.Character:FindFirstChildOfClass("Humanoid"):ChangeState("Jumping")
    end
end)
jumpBtn.MouseButton1Click:Connect(function()
    infJump = not infJump
    jumpBtn.Text = infJump and "Pulo Infinito (ON)" or "Pulo Infinito"
end)

-- No-clip
RunService.Stepped:Connect(function()
    if noclip and LocalPlayer.Character then
        for _, part in ipairs(LocalPlayer.Character:GetChildren()) do
            if part:IsA("BasePart") then
                part.CanCollide = false
            end
        end
    end
end)
noclipBtn.MouseButton1Click:Connect(function()
    noclip = not noclip
    noclipBtn.Text = noclip and "No-clip (ON)" or "No-clip"
end)

-- ESP Jogadores (contorno amarelo suave + nome)
local espFolder = Instance.new("Folder", workspace)
espFolder.Name = "ESPFolder"

local function createESP(plr)
    if plr ~= LocalPlayer and plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then
        local highlight = Instance.new("Highlight")
        highlight.Parent = plr.Character
        highlight.FillTransparency = 1
        highlight.OutlineColor = Color3.fromRGB(255, 220, 50)
        highlight.OutlineTransparency = 0

        local billboard = Instance.new("BillboardGui", espFolder)
        billboard.Adornee = plr.Character.HumanoidRootPart
        billboard.Size = UDim2.new(0,200,0,50)
        billboard.AlwaysOnTop = true

        local text = Instance.new("TextLabel", billboard)
        text.Size = UDim2.new(1,0,1,0)
        text.BackgroundTransparency = 1
        text.Text = plr.Name
        text.TextColor3 = Color3.fromRGB(255, 220, 50)
        text.Font = Enum.Font.GothamBold
        text.TextSize = 14
    end
end

espBtn.MouseButton1Click:Connect(function()
    espEnabled = not espEnabled
    espBtn.Text = espEnabled and "ESP Jogadores (ON)" or "ESP Jogadores"
    espFolder:ClearAllChildren()
    for _, plr in ipairs(Players:GetPlayers()) do
        if espEnabled then
            createESP(plr)
        else
            if plr.Character and plr.Character:FindFirstChild("Highlight") then
                plr.Character.Highlight:Destroy()
            end
        end
    end
end)

-- Velocidade
speedBtn.MouseButton1Click:Connect(function()
    speedBox.Visible = not speedBox.Visible
end)

speedBox.FocusLost:Connect(function(enterPressed)
    if enterPressed then
        local humanoid = LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
        if humanoid then
            local newSpeed = tonumber(speedBox.Text)
            if newSpeed then
                humanoid.WalkSpeed = newSpeed
            end
        end
        speedBox.Text = ""
        speedBox.Visible = false
    end
end)

-- Minimizar
local minimized = false
minimizeBtn.MouseButton1Click:Connect(function()
    minimized = not minimized
    container.Visible = not minimized
    main.Size = minimized and UDim2.new(0, 500, 0, 40) or UDim2.new(0, 500, 0, 400)
end)
