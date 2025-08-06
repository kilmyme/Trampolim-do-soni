‎local Players = game:GetService("Players")
‎local ReplicatedStorage = game:GetService("ReplicatedStorage")
‎local player = Players.LocalPlayer
‎
‎-- Garantir PlayerGui
‎local playerGui = player:FindFirstChild("PlayerGui")
‎if not playerGui then
‎repeat task.wait()
‎playerGui = player:FindFirstChild("PlayerGui")
‎until playerGui
‎end
‎
‎-- Criar GUI
‎local screenGui = Instance.new("ScreenGui")
‎screenGui.Name = "SpringJumpButtonGui"
‎screenGui.IgnoreGuiInset = true
‎screenGui.ResetOnSpawn = false
‎screenGui.DisplayOrder = 9999
‎
‎-- Tentar parentar no PlayerGui, senão usar CoreGui
‎local success = pcall(function()
‎screenGui.Parent = playerGui
‎end)
‎if not success then
‎screenGui.Parent = game:GetService("CoreGui")
‎end
‎
‎-- Criar botão
‎local button = Instance.new("TextButton")
‎button.Size = UDim2.new(0, 140, 0, 50)
‎button.Position = UDim2.new(0.8, 0, 0.8, 0)
‎button.BackgroundColor3 = Color3.fromRGB(50, 150, 255)
‎button.Text = "SpringJump"
‎button.TextColor3 = Color3.new(1, 1, 1)
‎button.Font = Enum.Font.GothamBold
‎button.TextScaled = true
‎button.BorderSizePixel = 0
‎button.ZIndex = 10
‎button.Parent = screenGui
‎
‎-- Tornar botão arrastável no toque e mouse
‎local dragging = false
‎local dragInput, dragStart, startPos
‎
‎button.InputBegan:Connect(function(input)
‎if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
‎dragging = true
‎dragStart = input.Position
‎startPos = button.Position
‎
‎input.Changed:Connect(function()
‎if input.UserInputState == Enum.UserInputState.End then
‎dragging = false
‎end
‎end)
‎end
‎end)
‎
‎button.InputChanged:Connect(function(input)
‎if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
‎local delta = input.Position - dragStart
‎button.Position = UDim2.new(
‎startPos.X.Scale,
‎startPos.X.Offset + delta.X,
‎startPos.Y.Scale,
‎startPos.Y.Offset + delta.Y
‎)
‎end
‎end)
‎
‎-- Evento SpringJumpFX
‎local springJumpEvent = ReplicatedStorage:WaitForChild("Remotes"):WaitForChild("Effects"):WaitForChild("SpringJumpFX")
‎
‎-- Quando clicar
‎button.MouseButton1Click:Connect(function()
‎local char = player.Character or player.CharacterAdded:Wait()
‎if char and char:FindFirstChild("HumanoidRootPart") then
‎local pos = char.HumanoidRootPart.Position
‎springJumpEvent:FireServer(pos)
‎end
‎end)
‎
