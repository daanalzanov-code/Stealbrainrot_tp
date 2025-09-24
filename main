-- Roblox Teleport Script - Телепорт к СВОЕЙ базе/AnimalTarget
-- Поместите этот скрипт в StarterPlayer > StarterPlayerScripts или StarterGui

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")

local player = Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local humanoidRootPart = character:WaitForChild("HumanoidRootPart")

-- ===== КОНФИГУРАЦИЯ =====
local TELEPORT_KEY = Enum.KeyCode.T -- Клавиша для телепорта
local MODEL_NAME = "f03b0700-962a-4900-958f-64f5684db7de" -- Название модели
local TARGET_PART_NAME = "AnimalTarget" -- Название целевой части

-- МЕТОДЫ ОПРЕДЕЛЕНИЯ СВОЕЙ БАЗЫ (выберите один):
local DETECTION_METHOD = "OWNER" -- Варианты: "OWNER", "TEAM", "DISTANCE", "ATTRIBUTE", "TYCOON"

-- Настройки для метода DISTANCE (ближайшая база при спавне)
local MAX_INITIAL_DISTANCE = 100 -- Максимальное расстояние от спавна до "своей" базы

-- ===== GUI =====
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "TeleportGUI"
screenGui.ResetOnSpawn = false
screenGui.Parent = player:WaitForChild("PlayerGui")

-- Главная кнопка телепорта
local teleportButton = Instance.new("TextButton")
teleportButton.Name = "TeleportButton"
teleportButton.Text = "📍 Teleport Home [T]"
teleportButton.Size = UDim2.new(0, 220, 0, 50)
teleportButton.Position = UDim2.new(1, -230, 0.5, -25)
teleportButton.BackgroundColor3 = Color3.new(0.1, 0.5, 0.2)
teleportButton.BorderSizePixel = 0
teleportButton.Font = Enum.Font.SourceSansBold
teleportButton.TextColor3 = Color3.new(1, 1, 1)
teleportButton.TextScaled = true
teleportButton.Parent = screenGui

-- Добавляем закругленные углы
local buttonCorner = Instance.new("UICorner")
buttonCorner.CornerRadius = UDim.new(0, 8)
buttonCorner.Parent = teleportButton

-- Информационная панель
local infoLabel = Instance.new("TextLabel")
infoLabel.Name = "InfoLabel"
infoLabel.Text = "🔍 Поиск вашей базы..."
infoLabel.Size = UDim2.new(0, 300, 0, 35)
infoLabel.Position = UDim2.new(1, -315, 0.5, 35)
infoLabel.BackgroundColor3 = Color3.new(0.1, 0.1, 0.1)
infoLabel.BackgroundTransparency = 0.2
infoLabel.BorderSizePixel = 0
infoLabel.Font = Enum.Font.SourceSans
infoLabel.TextColor3 = Color3.new(1, 1, 1)
infoLabel.TextScaled = true
infoLabel.Parent = screenGui

local infoCorner = Instance.new("UICorner")
infoCorner.CornerRadius = UDim.new(0, 5)
infoCorner.Parent = infoLabel

-- Панель выбора базы (если несколько подходящих)
local selectionFrame = Instance.new("Frame")
selectionFrame.Name = "SelectionFrame"
selectionFrame.Size = UDim2.new(0, 250, 0, 200)
selectionFrame.Position = UDim2.new(1, -260, 0.5, 80)
selectionFrame.BackgroundColor3 = Color3.new(0.1, 0.1, 0.1)
selectionFrame.BackgroundTransparency = 0.1
selectionFrame.BorderSizePixel = 0
selectionFrame.Visible = false
selectionFrame.Parent = screenGui

local frameCorner = Instance.new("UICorner")
frameCorner.CornerRadius = UDim.new(0, 8)
frameCorner.Parent = selectionFrame

local listLayout = Instance.new("UIListLayout")
listLayout.SortOrder = Enum.SortOrder.LayoutOrder
listLayout.Padding = UDim.new(0, 5)
listLayout.Parent = selectionFrame

-- Заголовок списка
local listTitle = Instance.new("TextLabel")
listTitle.Text = "🏠 Выберите вашу базу:"
listTitle.Size = UDim2.new(1, 0, 0, 30)
listTitle.BackgroundColor3 = Color3.new(0.2, 0.2, 0.2)
listTitle.TextColor3 = Color3.new(1, 1, 1)
listTitle.Font = Enum.Font.SourceSansBold
listTitle.TextScaled = true
listTitle.Parent = selectionFrame

-- ===== ПЕРЕМЕННЫЕ =====
local myTargetPart = nil -- Целевая часть владельца
local savedBasePosition = nil -- Сохраненная позиция базы
local myTycoon = nil -- Для tycoon игр

-- ===== ФУНКЦИИ ОПРЕДЕЛЕНИЯ ВЛАДЕЛЬЦА =====

-- Метод 1: По имени владельца в модели
local function findByOwnerName()
    local targets = {}
    
    for _, obj in pairs(workspace:GetDescendants()) do
        if obj:IsA("BasePart") and obj.Name == TARGET_PART_NAME then
            -- Ищем владельца в родителях
            local parent = obj.Parent
            while parent and parent ~= workspace do
                -- Проверяем различные варианты хранения имени владельца
                if parent:FindFirstChild("Owner") then
                    local owner = parent.Owner
                    if owner:IsA("StringValue") and owner.Value == player.Name then
                        table.insert(targets, obj)
                        break
                    elseif owner:IsA("ObjectValue") and owner.Value == player then
                        table.insert(targets, obj)
                        break
                    end
                end
                
                -- Проверяем имя модели (часто содержит имя игрока)
                if string.find(parent.Name:lower(), player.Name:lower()) then
                    table.insert(targets, obj)
                    break
                end
                
                -- Проверяем атрибуты
                if parent:GetAttribute("Owner") == player.Name or 
                   parent:GetAttribute("OwnerId") == player.UserId then
                    table.insert(targets, obj)
                    break
                end
                
                parent = parent.Parent
            end
        end
    end
    
    return targets
end

-- Метод 2: По команде игрока
local function findByTeam()
    if not player.Team then return {} end
    
    local targets = {}
    local teamColor = player.TeamColor
    
    for _, obj in pairs(workspace:GetDescendants()) do
        if obj:IsA("BasePart") and obj.Name == TARGET_PART_NAME then
            local parent = obj.Parent
            while parent and parent ~= workspace do
                -- Проверяем цвет команды в модели
                if parent:FindFirstChild("TeamColor") then
                    local tc = parent.TeamColor
                    if tc:IsA("BrickColorValue") and tc.Value == teamColor then
                        table.insert(targets, obj)
                        break
                    end
                end
                
                -- Проверяем по цвету партов
                if parent:IsA("BasePart") and parent.BrickColor == teamColor then
                    table.insert(targets, obj)
                    break
                end
                
                parent = parent.Parent
            end
        end
    end
    
    return targets
end

-- Метод 3: По расстоянию от спавна
local function findByDistance()
    if not savedBasePosition then
        -- При первом запуске сохраняем ближайшую базу
        local targets = {}
        local minDistance = math.huge
        local closestTarget = nil
        
        for _, obj in pairs(workspace:GetDescendants()) do
            if obj:IsA("BasePart") and obj.Name == TARGET_PART_NAME then
                local distance = (obj.Position - humanoidRootPart.Position).Magnitude
                if distance < MAX_INITIAL_DISTANCE and distance < minDistance then
                    minDistance = distance
                    closestTarget = obj
                end
            end
        end
        
        if closestTarget then
            savedBasePosition = closestTarget.Position
            return {closestTarget}
        end
    else
        -- Ищем базу по сохраненной позиции
        for _, obj in pairs(workspace:GetDescendants()) do
            if obj:IsA("BasePart") and obj.Name == TARGET_PART_NAME then
                if (obj.Position - savedBasePosition).Magnitude < 10 then
                    return {obj}
                end
            end
        end
    end
    
    return {}
end

-- Метод 4: Для Tycoon игр
local function findInTycoon()
    -- Поиск тайкуна игрока
    if not myTycoon then
        -- Вариант 1: Tycoons в папке
        local tycoonsFolder = workspace:FindFirstChild("Tycoons")
        if tycoonsFolder then
            for _, tycoon in pairs(tycoonsFolder:GetChildren()) do
                local owner = tycoon:FindFirstChild("Owner")
                if owner and ((owner:IsA("ObjectValue") and owner.Value == player) or 
                             (owner:IsA("StringValue") and owner.Value == player.Name)) then
                    myTycoon = tycoon
                    break
                end
            end
        end
        
        -- Вариант 2: По имени тайкуна
        for _, obj in pairs(workspace:GetChildren()) do
            if string.find(obj.Name:lower(), "tycoon") and 
               string.find(obj.Name:lower(), player.Name:lower()) then
                myTycoon = obj
                break
            end
        end
    end
    
    -- Ищем AnimalTarget в тайкуне
    if myTycoon then
        local targets = {}
        for _, obj in pairs(myTycoon:GetDescendants()) do
            if obj:IsA("BasePart") and obj.Name == TARGET_PART_NAME then
                table.insert(targets, obj)
            end
        end
        return targets
    end
    
    return {}
end

-- Главная функция поиска базы
local function findMyBase()
    local targets = {}
    
    -- Выбираем метод поиска
    if DETECTION_METHOD == "OWNER" then
        targets = findByOwnerName()
    elseif DETECTION_METHOD == "TEAM" then
        targets = findByTeam()
    elseif DETECTION_METHOD == "DISTANCE" then
        targets = findByDistance()
    elseif DETECTION_METHOD == "TYCOON" then
        targets = findInTycoon()
    else
        -- Если метод не указан, пробуем все
        targets = findByOwnerName()
        if #targets == 0 then targets = findInTycoon() end
        if #targets == 0 then targets = findByTeam() end
        if #targets == 0 then targets = findByDistance() end
    end
    
    return targets
end

-- Функция телепортации с эффектами
local function teleportToTarget(targetPart)
    if not targetPart or not targetPart:IsA("BasePart") then
        infoLabel.Text = "❌ База не найдена!"
        infoLabel.TextColor3 = Color3.new(1, 0.3, 0.3)
        wait(2)
        infoLabel.Text = "🔍 Используйте метод: " .. DETECTION_METHOD
        return
    end
    
    -- Обновляем персонажа
    character = player.Character
    if not character then return end
    
    humanoidRootPart = character:FindFirstChild("HumanoidRootPart")
    if not humanoidRootPart then return end
    
    -- Эффект телепортации (исчезновение)
    local effect1 = Instance.new("Part")
    effect1.Name = "TeleportEffect"
    effect1.Size = Vector3.new(3, 0.2, 3)
    effect1.Position = humanoidRootPart.Position - Vector3.new(0, 3, 0)
    effect1.Anchored = true
    effect1.CanCollide = false
    effect1.Material = Enum.Material.Neon
    effect1.BrickColor = BrickColor.new("Lime green")
    effect1.Transparency = 0.3
    effect1.Shape = Enum.PartType.Cylinder
    effect1.Parent = workspace
    
    -- Анимация расширения круга
    local tween1 = TweenService:Create(effect1, 
        TweenInfo.new(0.5, Enum.EasingStyle.Quad, Enum.EasingDirection.Out),
        {Size = Vector3.new(10, 0.2, 10), Transparency = 1}
    )
    tween1:Play()
    
    wait(0.2)
    
    -- Телепортация
    humanoidRootPart.CFrame = targetPart.CFrame + Vector3.new(0, 5, 0)
    
    -- Эффект появления
    local effect2 = effect1:Clone()
    effect2.Position = humanoidRootPart.Position - Vector3.new(0, 3, 0)
    effect2.Size = Vector3.new(10, 0.2, 10)
    effect2.Transparency = 1
    effect2.Parent = workspace
    
    local tween2 = TweenService:Create(effect2,
        TweenInfo.new(0.5, Enum.EasingStyle.Quad, Enum.EasingDirection.In),
        {Size = Vector3.new(3, 0.2, 3), Transparency = 0.3}
    )
    tween2:Play()
    
    -- Звуковой эффект (если есть)
    local sound = Instance.new("Sound")
    sound.SoundId = "rbxasset://sounds/electronicpingshort.wav"
    sound.Volume = 0.5
    sound.Parent = humanoidRootPart
    sound:Play()
    
    -- Очистка эффектов
    game:GetService("Debris"):AddItem(effect1, 1)
    game:GetService("Debris"):AddItem(effect2, 1)
    game:GetService("Debris"):AddItem(sound, 2)
    
    -- Обновление GUI
    infoLabel.Text = "✅ Телепортирован на базу!"
    infoLabel.TextColor3 = Color3.new(0.3, 1, 0.3)
    
    -- Сохраняем позицию базы
    savedBasePosition = targetPart.Position
end

-- Функция выбора базы из списка
local function showBaseSelection(targets)
    if #targets == 0 then
        infoLabel.Text = "❌ Ваша база не найдена"
        infoLabel.TextColor3 = Color3.new(1, 0.3, 0.3)
        return
    elseif #targets == 1 then
        myTargetPart = targets[1]
        teleportToTarget(myTargetPart)
        return
    end
    
    -- Показываем список для выбора
    selectionFrame.Visible = true
    
    -- Очищаем старые кнопки
    for _, child in pairs(selectionFrame:GetChildren()) do
        if child:IsA("TextButton") then
            child:Destroy()
        end
    end
    
    -- Создаем кнопки для каждой базы
    for i, target in ipairs(targets) do
        local button = Instance.new("TextButton")
        button.Text = string.format("База %d [%.0f studs]", i, (target.Position - humanoidRootPart.Position).Magnitude)
        button.Size = UDim2.new(1, -10, 0, 35)
        button.BackgroundColor3 = Color3.new(0.2, 0.4, 0.2)
        button.TextColor3 = Color3.new(1, 1, 1)
        button.Font = Enum.Font.SourceSans
        button.TextScaled = true
        button.Parent = selectionFrame
        
        local btnCorner = Instance.new("UICorner")
        btnCorner.CornerRadius = UDim.new(0, 5)
        btnCorner.Parent = button
        
        button.MouseButton1Click:Connect(function()
            myTargetPart = target
            teleportToTarget(myTargetPart)
            selectionFrame.Visible = false
        end)
        
        -- Эффект наведения
        button.MouseEnter:Connect(function()
            button.BackgroundColor3 = Color3.new(0.3, 0.5, 0.3)
        end)
        
        button.MouseLeave:Connect(function()
            button.BackgroundColor3 = Color3.new(0.2, 0.4, 0.2)
        end)
    end
end

-- Основная функция телепортации
local function teleportHome()
    local targets = findMyBase()
    
    if #targets == 0 then
        infoLabel.Text = "❌ База не найдена. Метод: " .. DETECTION_METHOD
        infoLabel.TextColor3 = Color3.new(1, 0.3, 0.3)
        
        -- Пробуем все методы
        infoLabel.Text = "🔄 Поиск всеми методами..."
        wait(0.5)
        
        for _, method in ipairs({"OWNER", "TYCOON", "TEAM", "DISTANCE"}) do
            DETECTION_METHOD = method
            targets = findMyBase()
            if #targets > 0 then
                infoLabel.Text = "✅ Найдено методом: " .. method
                break
            end
        end
    end
    
    if #targets == 1 then
        myTargetPart = targets[1]
        teleportToTarget(myTargetPart)
    elseif #targets > 1 then
        showBaseSelection(targets)
    else
        infoLabel.Text = "❌ База не найдена!"
        infoLabel.TextColor3 = Color3.new(1, 0.3, 0.3)
    end
end

-- ===== ОБРАБОТЧИКИ СОБЫТИЙ =====

-- Кнопка GUI
teleportButton.MouseButton1Click:Connect(teleportHome)

-- Горячая клавиша
UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end
    
    if input.KeyCode == TELEPORT_KEY then
        teleportHome()
    elseif input.KeyCode == Enum.KeyCode.H then -- H - скрыть/показать GUI
        screenGui.Enabled = not screenGui.Enabled
    end
end)

-- Обновление при респавне
player.CharacterAdded:Connect(function(newCharacter)
    character = newCharacter
    humanoidRootPart = character:WaitForChild("HumanoidRootPart")
    wait(2) -- Ждем загрузки мира
    
    -- Автопоиск базы при респавне
    local targets = findMyBase()
    if #targets == 1 then
        myTargetPart = targets[1]
        infoLabel.Text = "✅ База найдена"
        infoLabel.TextColor3 = Color3.new(0.3, 1, 0.3)
    elseif #targets > 1 then
        infoLabel.Text = "🏠 Найдено баз: " .. #targets
        infoLabel.TextColor3 = Color3.new(1, 1, 0.3)
    else
        infoLabel.Text = "⚠️ База не обнаружена"
        infoLabel.TextColor3 = Color3.new(1, 0.5, 0)
    end
end)

-- Эффект пульсации кнопки
spawn(function()
    while wait(2) do
        if myTargetPart then
            local tween = TweenService:Create(teleportButton,
                TweenInfo.new(0.5, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut),
                {BackgroundColor3 = Color3.new(0.2, 0.6, 0.3)}
            )
            tween:Play()
            wait(0.5)
            local tween2 = TweenService:Create(teleportButton,
                TweenInfo.new(0.5, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut),
                {BackgroundColor3 = Color3.new(0.1, 0.5, 0.2)}
            )
            tween2:Play()
        end
    end
end)

-- ===== ИНИЦИАЛИЗАЦИЯ =====
wait(2)
local initialTargets = findMyBase()
if #initialTargets == 1 then
    myTargetPart = initialTargets[1]
    infoLabel.Text = "✅ Ваша база найдена!"
    infoLabel.TextColor3 = Color3.new(0.3, 1, 0.3)
elseif #initialTargets > 1 then
    infoLabel.Text = "🏠 Найдено баз: " .. #initialTargets .. " (выберите)"
    infoLabel.TextColor3 = Color3.new(1, 1, 0.3)
else
    infoLabel.Text = "⚠️ Настройте DETECTION_METHOD"
    infoLabel.TextColor3 = Color3.new(1, 0.5, 0)
end

print("=" .. string.rep("=", 40))
print("✅ TELEPORT TO BASE SCRIPT LOADED")
print("=" .. string.rep("=", 40))
print("📍 Нажмите T - телепорт на базу")
print("📍 Нажмите H - скрыть/показать GUI")
print("🔍 Метод поиска: " .. DETECTION_METHOD)
print("🏠 Найдено баз: " .. #initialTargets)
print("=" .. string.rep("=", 40))
