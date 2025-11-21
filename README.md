local UserInputService = game:GetService("UserInputService")
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local player = Players.LocalPlayer
local camera = game.Workspace.CurrentCamera
local gui = Instance.new("ScreenGui")
gui.Parent = player.PlayerGui
gui.Name = "AimbotGUI"

-- Botão principal
local button = Instance.new("TextButton")
button.Size = UDim2.new(0, 40, 0, 40)
button.Position = UDim2.new(0.5, -20, 0.5, -20)
button.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
button.Text = ""
button.Parent = gui

-- Menu
local menu = Instance.new("Frame")
menu.Size = UDim2.new(0, 180, 0, 250)
menu.Position = UDim2.new(0.5, -90, 0.5, -125)
menu.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
menu.Visible = false
menu.Parent = gui

-- Adiciona borda ao menu
local border = Instance.new("UIStroke")
border.Thickness = 2
border.Color = Color3.fromRGB(100, 100, 100)
border.Parent = menu

-- Botão "Selecionar Bloco"
local selectBlockButton = Instance.new("TextButton")
selectBlockButton.Size = UDim2.new(0, 140, 0, 30)
selectBlockButton.Position = UDim2.new(0, 20, 0, 20)
selectBlockButton.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
selectBlockButton.Text = "Selecionar Bloco"
selectBlockButton.TextColor3 = Color3.fromRGB(255, 255, 255)
selectBlockButton.TextSize = 14
selectBlockButton.Parent = menu

local selectBlockBorder = Instance.new("UIStroke")
selectBlockBorder.Thickness = 1
selectBlockBorder.Color = Color3.fromRGB(100, 100, 100)
selectBlockBorder.Parent = selectBlockButton

-- Botão "Ativar AIM"
local activateAimButton = Instance.new("TextButton")
activateAimButton.Size = UDim2.new(0, 140, 0, 30)
activateAimButton.Position = UDim2.new(0, 20, 0, 200)
activateAimButton.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
activateAimButton.Text = "Ativar AIM"
activateAimButton.TextColor3 = Color3.fromRGB(255, 255, 255)
activateAimButton.TextSize = 14
activateAimButton.Parent = menu

local activateAimBorder = Instance.new("UIStroke")
activateAimBorder.Thickness = 1
activateAimBorder.Color = Color3.fromRGB(100, 100, 100)
activateAimBorder.Parent = activateAimButton

-- Texto para exibir o nome do bloco
local blockNameLabel = Instance.new("TextLabel")
blockNameLabel.Size = UDim2.new(0, 140, 0, 30)
blockNameLabel.Position = UDim2.new(0, 20, 0, 110)
blockNameLabel.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
blockNameLabel.Text = "Nenhum bloco selecionado"
blockNameLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
blockNameLabel.TextSize = 12
blockNameLabel.TextWrapped = true
blockNameLabel.Parent = menu

local blockNameBorder = Instance.new("UIStroke")
blockNameBorder.Thickness = 1
blockNameBorder.Color = Color3.fromRGB(100, 100, 100)
blockNameBorder.Parent = blockNameLabel

-- Variáveis para arrastar o botão
local draggingButton = false
local dragStartButton = nil
local startPosButton = nil

-- Variáveis para arrastar o menu
local draggingMenu = false
local dragStartMenu = nil
local startPosMenu = nil

-- Variáveis para aimbot
local selectedBlock = nil
local aimActive = false
local selectingBlock = false
local mouseConnection = nil

-- Função para alternar visibilidade do menu
button.MouseButton1Click:Connect(function()
	menu.Visible = not menu.Visible
end)

-- Lógica para arrastar o botão (mouse e toque)
button.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		draggingButton = true
		dragStartButton = input.Position
		startPosButton = button.Position
	end
end)

button.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		draggingButton = false
	end
end)

-- Lógica para arrastar o menu (mouse e toque)
menu.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		draggingMenu = true
		dragStartMenu = input.Position
		startPosMenu = menu.Position
	end
end)

menu.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		draggingMenu = false
	end
end)

-- Atualiza a posição durante o arrastar (mouse e toque)
UserInputService.InputChanged:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
		if draggingButton then
			local delta = input.Position - dragStartButton
			button.Position = UDim2.new(startPosButton.X.Scale, startPosButton.X.Offset + delta.X, startPosButton.Y.Scale, startPosButton.Y.Offset + delta.Y)
		end
		if draggingMenu then
			local delta = input.Position - dragStartMenu
			menu.Position = UDim2.new(startPosMenu.X.Scale, startPosMenu.X.Offset + delta.X, startPosMenu.Y.Scale, startPosMenu.Y.Offset + delta.Y)
		end
	end
end)

-- Função para selecionar bloco
selectBlockButton.MouseButton1Click:Connect(function()
	selectingBlock = not selectingBlock
	selectBlockButton.BackgroundColor3 = selectingBlock and Color3.fromRGB(0, 150, 0) or Color3.fromRGB(50, 50, 50)
	if selectingBlock then
		if mouseConnection then
			mouseConnection:Disconnect()
		end
		local mouse = player:GetMouse()
		mouseConnection = mouse.Button1Down:Connect(function()
			local ray = camera:ScreenPointToRay(mouse.X, mouse.Y)
			local raycastParams = RaycastParams.new()
			raycastParams.FilterType = Enum.RaycastFilterType.Blacklist
			raycastParams.FilterDescendantsInstances = {player.Character}
			local raycastResult = workspace:Raycast(ray.Origin, ray.Direction * 1000, raycastParams)
			if raycastResult and raycastResult.Instance then
				selectedBlock = raycastResult.Instance
				blockNameLabel.Text = selectedBlock.Name
				print("Bloco selecionado: " .. selectedBlock.Name)
				selectingBlock = false
				selectBlockButton.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
				mouseConnection:Disconnect()
				mouseConnection = nil
			end
		end)
	else
		if mouseConnection then
			mouseConnection:Disconnect()
			mouseConnection = nil
		end
	end
end)

-- Função para ativar/desativar aimbot
activateAimButton.MouseButton1Click:Connect(function()
	aimActive = not aimActive
	activateAimButton.BackgroundColor3 = aimActive and Color3.fromRGB(0, 150, 0) or Color3.fromRGB(50, 50, 50)
	activateAimButton.Text = aimActive and "Desativar AIM" or "Ativar AIM"
end)

-- Loop para rastrear o bloco com a câmera
RunService.RenderStepped:Connect(function()
	if aimActive and selectedBlock and selectedBlock.Parent then
		camera.CameraType = Enum.CameraType.Custom
		local blockPosition = selectedBlock.Position
		local currentCFrame = camera.CFrame
		local lookAtCFrame = CFrame.new(currentCFrame.Position, blockPosition)
		camera.CFrame = CFrame.new(currentCFrame.Position) * lookAtCFrame.Rotation
	elseif aimActive and (not selectedBlock or not selectedBlock.Parent) then
		aimActive = false
		activateAimButton.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
		activateAimButton.Text = "Ativar AIM"
		camera.CameraType = Enum.CameraType.Custom
		blockNameLabel.Text = "Nenhum bloco selecionado"
	else
		camera.CameraType = Enum.CameraType.Custom
	end
end)
