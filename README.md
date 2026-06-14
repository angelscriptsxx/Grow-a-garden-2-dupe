local ScreenGui = Instance.new("ScreenGui")
local Main = Instance.new("Frame")
local Stroke = Instance.new("UIStroke")
local Corner = Instance.new("UICorner")
local Title = Instance.new("TextLabel")
local MinimizeButton = Instance.new("TextButton")
local ContentFrame = Instance.new("Frame")
local ItemNameBox = Instance.new("TextBox")
local SearchButton = Instance.new("TextButton")
local Dupe = Instance.new("TextButton")
local Dupe2x = Instance.new("TextButton")
local Status = Instance.new("TextLabel")
local SelectedItem = Instance.new("TextLabel")

ScreenGui.Parent = game:GetService("CoreGui")

-- Main Frame (REDUCED SIZE)
Main.Parent = ScreenGui
Main.Size = UDim2.new(0, 320, 0, 280)
Main.Position = UDim2.new(0.5, -160, 0.5, -140)
Main.BackgroundColor3 = Color3.fromRGB(70, 85, 105)
Main.BackgroundTransparency = 0.35
Main.Active = true
Main.Draggable = true
Main.ClipsDescendants = true

Corner.CornerRadius = UDim.new(0, 12)
Corner.Parent = Main

Stroke.Parent = Main
Stroke.Color = Color3.fromRGB(0, 140, 255)
Stroke.Thickness = 2

-- Title Bar
Title.Parent = Main
Title.Size = UDim2.new(1, 0, 0, 30)
Title.BackgroundTransparency = 1
Title.Text = "🐾 PET DUPLICATOR 🐾"
Title.TextColor3 = Color3.fromRGB(255,255,255)
Title.TextScaled = true
Title.Font = Enum.Font.GothamBold

-- Minimize Button
MinimizeButton.Parent = Main
MinimizeButton.Size = UDim2.new(0, 25, 0, 25)
MinimizeButton.Position = UDim2.new(1, -28, 0, 3)
MinimizeButton.Text = "−"
MinimizeButton.TextColor3 = Color3.fromRGB(255,255,255)
MinimizeButton.BackgroundColor3 = Color3.fromRGB(50, 50, 70)
MinimizeButton.Font = Enum.Font.GothamBold
MinimizeButton.TextSize = 20

-- Content Frame (what gets minimized)
ContentFrame.Parent = Main
ContentFrame.Size = UDim2.new(1, 0, 1, -30)
ContentFrame.Position = UDim2.new(0, 0, 0, 30)
ContentFrame.BackgroundTransparency = 1

-- Caixa de texto
ItemNameBox.Parent = ContentFrame
ItemNameBox.Size = UDim2.new(0.65, 0, 0, 35)
ItemNameBox.Position = UDim2.new(0.1, 0, 0.08, 0)
ItemNameBox.PlaceholderText = "Pet: Frog, Deer, Raccoon..."
ItemNameBox.Text = ""
ItemNameBox.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
ItemNameBox.TextColor3 = Color3.fromRGB(0, 0, 0)
ItemNameBox.Font = Enum.Font.Gotham
ItemNameBox.TextSize = 14

-- Botão Buscar
SearchButton.Parent = ContentFrame
SearchButton.Size = UDim2.new(0.2, 0, 0, 35)
SearchButton.Position = UDim2.new(0.77, 0, 0.08, 0)
SearchButton.Text = "🔍"
SearchButton.BackgroundColor3 = Color3.fromRGB(50, 50, 200)
SearchButton.TextColor3 = Color3.fromRGB(255,255,255)
SearchButton.Font = Enum.Font.GothamBold
SearchButton.TextSize = 16

-- Botão DUPE (1x)
Dupe.Parent = ContentFrame
Dupe.Size = UDim2.new(0.7, 0, 0, 38)
Dupe.Position = UDim2.new(0.15, 0, 0.32, 0)
Dupe.Text = "✨ DUPE (1x) ✨"
Dupe.BackgroundColor3 = Color3.fromRGB(0, 110, 220)
Dupe.TextColor3 = Color3.fromRGB(255,255,255)
Dupe.Font = Enum.Font.GothamBold
Dupe.TextSize = 14

-- Botão DUPE 2X
Dupe2x.Parent = ContentFrame
Dupe2x.Size = UDim2.new(0.7, 0, 0, 38)
Dupe2x.Position = UDim2.new(0.15, 0, 0.52, 0)
Dupe2x.Text = "💎 DUPE (2x) 💎"
Dupe2x.BackgroundColor3 = Color3.fromRGB(220, 80, 0)
Dupe2x.TextColor3 = Color3.fromRGB(255,255,255)
Dupe2x.Font = Enum.Font.GothamBold
Dupe2x.TextSize = 14

-- Status
Status.Parent = ContentFrame
Status.Size = UDim2.new(1, -15, 0, 30)
Status.Position = UDim2.new(0, 8, 0.7, 0)
Status.BackgroundTransparency = 1
Status.Text = "✏️ Digite o nome e clique 🔍"
Status.TextColor3 = Color3.fromRGB(220,220,220)
Status.TextScaled = true
Status.Font = Enum.Font.Gotham

-- Selected Item
SelectedItem.Parent = ContentFrame
SelectedItem.Size = UDim2.new(1, -15, 0, 28)
SelectedItem.Position = UDim2.new(0, 8, 0.86, 0)
SelectedItem.BackgroundTransparency = 1
SelectedItem.Text = "📦 Nenhum item selecionado"
SelectedItem.TextColor3 = Color3.fromRGB(255, 200, 100)
SelectedItem.TextScaled = true
SelectedItem.Font = Enum.Font.Gotham

-- Variáveis
local selectedTool = nil
local player = game.Players.LocalPlayer
local minimized = false
local originalHeight = 280
local minimizedHeight = 30

-- Função Minimizar
local function toggleMinimize()
    minimized = not minimized
    if minimized then
        Main.Size = UDim2.new(0, 320, 0, minimizedHeight)
        MinimizeButton.Text = "+"
        ContentFrame.Visible = false
    else
        Main.Size = UDim2.new(0, 320, 0, originalHeight)
        MinimizeButton.Text = "−"
        ContentFrame.Visible = true
    end
end

MinimizeButton.MouseButton1Click:Connect(toggleMinimize)

-- Função para encontrar item pelo nome
local function findItemByName(itemName)
    if not itemName or itemName == "" then
        Status.Text = "⚠️ Digite um nome!"
        Status.TextColor3 = Color3.fromRGB(255, 100, 100)
        return nil
    end
    
    local character = player.Character
    local backpack = player.Backpack
    
    if character then
        for _, tool in pairs(character:GetChildren()) do
            if tool:IsA("Tool") or tool:IsA("HopperBin") then
                if string.lower(tool.Name):find(string.lower(itemName)) or string.lower(itemName):find(string.lower(tool.Name)) then
                    return tool
                end
            end
        end
    end
    
    for _, tool in pairs(backpack:GetChildren()) do
        if tool:IsA("Tool") or tool:IsA("HopperBin") then
            if string.lower(tool.Name):find(string.lower(itemName)) or string.lower(itemName):find(string.lower(tool.Name)) then
                return tool
            end
        end
    end
    
    return nil
end

-- Função para listar itens
local function listAllItems()
    local items = {}
    local character = player.Character
    local backpack = player.Backpack
    
    if character then
        for _, tool in pairs(character:GetChildren()) do
            if tool:IsA("Tool") or tool:IsA("HopperBin") then
                table.insert(items, tool.Name)
            end
        end
    end
    
    for _, tool in pairs(backpack:GetChildren()) do
        if tool:IsA("Tool") or tool:IsA("HopperBin") then
            table.insert(items, tool.Name)
        end
    end
    
    return items
end

-- Atualizar display
local function updateSelectedItemDisplay()
    if selectedTool and selectedTool.Parent and (selectedTool.Parent == player.Character or selectedTool.Parent == player.Backpack) then
        SelectedItem.Text = "📦 " .. selectedTool.Name
        Status.Text = "✅ Clique em DUPE!"
        Status.TextColor3 = Color3.fromRGB(100, 255, 100)
    else
        SelectedItem.Text = "📦 Nenhum"
        selectedTool = nil
    end
end

-- Função para duplicar
local function duplicateItem(times)
    if not selectedTool then
        Status.Text = "❌ Busque um pet primeiro!"
        Status.TextColor3 = Color3.fromRGB(255, 100, 100)
        wait(1.2)
        Status.Text = "✏️ Digite o nome e clique 🔍"
        Status.TextColor3 = Color3.fromRGB(220,220,220)
        return false
    end
    
    local tool = selectedTool
    if not tool.Parent or (tool.Parent ~= player.Character and tool.Parent ~= player.Backpack) then
        Status.Text = "❌ Pet não encontrado!"
        Status.TextColor3 = Color3.fromRGB(255, 100, 100)
        selectedTool = nil
        updateSelectedItemDisplay()
        return false
    end
    
    local backpack = player.Backpack
    local successCount = 0
    
    for i = 1, times do
        local clone = tool:Clone()
        clone.Parent = backpack
        successCount = successCount + 1
        wait(0.1)
    end
    
    Status.Text = "✅ " .. successCount .. "x " .. tool.Name
    Status.TextColor3 = Color3.fromRGB(100, 255, 100)
    
    Dupe.BackgroundColor3 = Color3.fromRGB(0, 255, 0)
    Dupe2x.BackgroundColor3 = Color3.fromRGB(0, 255, 0)
    wait(0.3)
    Dupe.BackgroundColor3 = Color3.fromRGB(0, 110, 220)
    Dupe2x.BackgroundColor3 = Color3.fromRGB(220, 80, 0)
    
    wait(1.5)
    Status.Text = "✏️ Digite o nome e clique 🔍"
    Status.TextColor3 = Color3.fromRGB(220,220,220)
    
    return true
end

-- Botão Buscar
SearchButton.MouseButton1Click:Connect(function()
    local searchName = ItemNameBox.Text
    if searchName == "" then
        Status.Text = "⚠️ Digite um nome!"
        Status.TextColor3 = Color3.fromRGB(255, 100, 100)
        wait(1)
        Status.Text = "✏️ Digite o nome e clique 🔍"
        Status.TextColor3 = Color3.fromRGB(220,220,220)
        return
    end
    
    Status.Text = "🔍 Buscando: " .. searchName
    Status.TextColor3 = Color3.fromRGB(255, 255, 100)
    
    local found = findItemByName(searchName)
    
    if found then
        selectedTool = found
        updateSelectedItemDisplay()
        Status.Text = "✅ Encontrado: " .. found.Name
        Status.TextColor3 = Color3.fromRGB(100, 255, 100)
        
        SearchButton.BackgroundColor3 = Color3.fromRGB(0, 255, 0)
        wait(0.2)
        SearchButton.BackgroundColor3 = Color3.fromRGB(50, 50, 200)
    else
        local items = listAllItems()
        if #items > 0 then
            Status.Text = "❌ Não encontrado! Itens: " .. table.concat(items, ", ")
        else
            Status.Text = "❌ Nenhum item no inventário!"
        end
        Status.TextColor3 = Color3.fromRGB(255, 100, 100)
        selectedTool = nil
        updateSelectedItemDisplay()
        
        SearchButton.BackgroundColor3 = Color3.fromRGB(255, 0, 0)
        wait(0.2)
        SearchButton.BackgroundColor3 = Color3.fromRGB(50, 50, 200)
    end
end)

-- Botões de duplicação
Dupe.MouseButton1Click:Connect(function()
    duplicateItem(1)
end)

Dupe2x.MouseButton1Click:Connect(function()
    duplicateItem(2)
end)

-- Efeitos hover
Dupe.MouseEnter:Connect(function()
    Dupe.BackgroundColor3 = Color3.fromRGB(0, 150, 255)
end)
Dupe.MouseLeave:Connect(function()
    Dupe.BackgroundColor3 = Color3.fromRGB(0, 110, 220)
end)

Dupe2x.MouseEnter:Connect(function()
    Dupe2x.BackgroundColor3 = Color3.fromRGB(255, 120, 0)
end)
Dupe2x.MouseLeave:Connect(function()
    Dupe2x.BackgroundColor3 = Color3.fromRGB(220, 80, 0)
end)

SearchButton.MouseEnter:Connect(function()
    SearchButton.BackgroundColor3 = Color3.fromRGB(80, 80, 255)
end)
SearchButton.MouseLeave:Connect(function()
    SearchButton.BackgroundColor3 = Color3.fromRGB(50, 50, 200)
end)

MinimizeButton.MouseEnter:Connect(function()
    MinimizeButton.BackgroundColor3 = Color3.fromRGB(100, 100, 120)
end)
MinimizeButton.MouseLeave:Connect(function()
    MinimizeButton.BackgroundColor3 = Color3.fromRGB(50, 50, 70)
end)

-- Atalho Enter
ItemNameBox.FocusLost:Connect(function(enterPressed)
    if enterPressed then
        SearchButton.MouseButton1Click:Fire()
    end
end)

print("🐾 PET DUPLICATOR - Tamanho reduzido!")
print("✏️ Digite o nome do PET e clique em 🔍")
