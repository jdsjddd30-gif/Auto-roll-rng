-- Auto Roll Public Server Teleporter

local Players = game:GetService("Players")
local TeleportService = game:GetService("TeleportService")

local player = Players.LocalPlayer

local TARGET_JOB_ID = "73d8d619-2bf7-484a-8ad6-fa32e11c2b60"
local PLACE_ID = 109983668079237

local gui = Instance.new("ScreenGui")
gui.Name = "AutoRollGUI"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local openButton = Instance.new("TextButton")
openButton.Size = UDim2.new(0, 150, 0, 45)
openButton.Position = UDim2.new(0, 20, 0.5, -22)
openButton.BackgroundColor3 = Color3.fromRGB(25,25,35)
openButton.Text = "OPEN GUI"
openButton.TextColor3 = Color3.new(1,1,1)
openButton.TextSize = 16
openButton.Font = Enum.Font.GothamBold
openButton.Parent = gui

Instance.new("UICorner", openButton).CornerRadius = UDim.new(0,12)

local frame = Instance.new("Frame")
frame.Size = UDim2.new(0,280,0,150)
frame.Position = UDim2.new(0.5,-140,0.5,-75)
frame.BackgroundColor3 = Color3.fromRGB(20,20,28)
frame.Visible = false
frame.Parent = gui

Instance.new("UICorner", frame).CornerRadius = UDim.new(0,15)

local autoRoll = Instance.new("TextButton")
autoRoll.Size = UDim2.new(0,220,0,60)
autoRoll.Position = UDim2.new(0.5,-110,0.5,-30)
autoRoll.BackgroundColor3 = Color3.fromRGB(90,60,200)
autoRoll.Text = "AUTO ROLL"
autoRoll.TextColor3 = Color3.new(1,1,1)
autoRoll.TextSize = 22
autoRoll.Font = Enum.Font.GothamBold
autoRoll.Parent = frame

Instance.new("UICorner", autoRoll).CornerRadius = UDim.new(0,12)

openButton.MouseButton1Click:Connect(function()
	frame.Visible = true
	openButton.Visible = false
end)

autoRoll.MouseButton1Click:Connect(function()
	TeleportService:TeleportToPlaceInstance(
		PLACE_ID,
		TARGET_JOB_ID,
		player
	)
end)
