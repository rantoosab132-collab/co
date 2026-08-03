local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Workspace = game:GetService("Workspace")

local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")
local Backpack = LocalPlayer:WaitForChild("Backpack")

-- 1. Remote References
local CaughRemote = ReplicatedStorage:WaitForChild("FishDev"):WaitForChild("Remote"):WaitForChild("CaughRemote")
local SellRemote = Workspace:WaitForChild("FishingSeller"):WaitForChild("dialogScript"):WaitForChild("RemoteEvent")

local MAX_BACKPACK_SIZE = 50 

--------------------------------------------------------------------------------
-- 1. สร้าง ScreenGui & Main Window
--------------------------------------------------------------------------------
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "AutoFishFarmGui"
screenGui.ResetOnSpawn = false
screenGui.Parent = PlayerGui

-- หน้าต่างหลัก (Main Frame)
local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainFrame"
mainFrame.Size = UDim2.new(0, 260, 0, 150)
mainFrame.Position = UDim2.new(0.5, -130, 0.5, -75)
mainFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 40)
mainFrame.BorderSizePixel = 0
mainFrame.Active = true
mainFrame.Draggable = true
mainFrame.Parent = screenGui

local uiCorner = Instance.new("UICorner")
uiCorner.CornerRadius = UDim.new(0, 12)
uiCorner.Parent = mainFrame

-- ปุ่มย่อหน้าจอ (Minimize Button - มุมขวาบน)
local minimizeBtn = Instance.new("TextButton")
minimizeBtn.Name = "MinimizeBtn"
minimizeBtn.Size = UDim2.new(0, 24, 0, 24)
minimizeBtn.Position = UDim2.new(1, -30, 0, 6)
minimizeBtn.BackgroundColor3 = Color3.fromRGB(60, 60, 75)
minimizeBtn.Text = "—"
minimizeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
minimizeBtn.TextSize = 14
minimizeBtn.Font = Enum.Font.GothamBold
minimizeBtn.Parent = mainFrame

local minCorner = Instance.new("UICorner")
minCorner.CornerRadius = UDim.new(1, 0)
minCorner.Parent = minimizeBtn

-- หัวข้อ (Title)
local titleLabel = Instance.new("TextLabel")
titleLabel.Size = UDim2.new(1, -40, 0, 35)
titleLabel.Position = UDim2.new(0, 10, 0, 0)
titleLabel.BackgroundTransparency = 1
titleLabel.Text = "⚡ Fast Fish AutoFarm"
titleLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
titleLabel.TextSize = 16
titleLabel.Font = Enum.Font.GothamBold
titleLabel.TextXAlignment = Enum.TextXAlignment.Left
titleLabel.Parent = mainFrame

-- สถานะ (Status Label)
local statusLabel = Instance.new("TextLabel")
statusLabel.Size = UDim2.new(1, 0, 0, 30)
statusLabel.Position = UDim2.new(0, 0, 0, 35)
statusLabel.BackgroundTransparency = 1
statusLabel.Text = "สถานะ: พร้อมทำงาน"
statusLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
statusLabel.TextSize = 13
statusLabel.Font = Enum.Font.Gotham
statusLabel.Parent = mainFrame

-- ปุ่ม Toggle เริ่ม/หยุด
local toggleButton = Instance.new("TextButton")
toggleButton.Size = UDim2.new(0.85, 0, 0, 40)
toggleButton.Position = UDim2.new(0.075, 0, 0, 85)
toggleButton.BackgroundColor3 = Color3.fromRGB(46, 204, 113)
toggleButton.Text = "เริ่มทำงานอัตโนมัติ"
toggleButton.TextColor3 = Color3.fromRGB(255, 255, 255)
toggleButton.TextSize = 15
toggleButton.Font = Enum.Font.GothamBold
toggleButton.Parent = mainFrame

local btnCorner = Instance.new("UICorner")
btnCorner.CornerRadius = UDim.new(0, 8)
btnCorner.Parent = toggleButton

--------------------------------------------------------------------------------
-- 2. สร้าง ปุ่มย่อวงกลม (Circle Logo Badge)
--------------------------------------------------------------------------------
local circleLogo = Instance.new("TextButton")
circleLogo.Name = "CircleLogo"
circleLogo.Size = UDim2.new(0, 50, 0, 50)
circleLogo.Position = UDim2.new(0.05, 0, 0.4, 0) -- โผล่อยู่ฝั่งซ้ายของจอ
circleLogo.BackgroundColor3 = Color3.fromRGB(0, 170, 255)
circleLogo.Text = "🐟"
circleLogo.TextSize = 24
circleLogo.Visible = false -- ซ่อนไว้ก่อน
circleLogo.Active = true
circleLogo.Draggable = true -- ลากปุ่มวงกลมไปวางตรงไหนของจอก็ได้!
circleLogo.Parent = screenGui

local logoCorner = Instance.new("UICorner")
logoCorner.CornerRadius = UDim.new(1, 0) -- ทำให้เป็นวงกลมสมบูรณ์
logoCorner.Parent = circleLogo

-- เส้นขอบสีขาวเพิ่มความสวยงาม
local logoStroke = Instance.new("UIStroke")
logoStroke.Thickness = 2
logoStroke.Color = Color3.fromRGB(255, 255, 255)
logoStroke.Parent = circleLogo

--------------------------------------------------------------------------------
-- 3. ระบบ Minimize / Restore GUI
--------------------------------------------------------------------------------
minimizeBtn.MouseButton1Click:Connect(function()
	mainFrame.Visible = false
	circleLogo.Visible = true
end)

circleLogo.MouseButton1Click:Connect(function()
	circleLogo.Visible = false
	mainFrame.Visible = true
end)

--------------------------------------------------------------------------------
-- 4. ระบบ Auto Spawn + Instant Stop Sell (ระบบเดิม)
--------------------------------------------------------------------------------
local isRunning = false

local function getInventoryCount()
	local count = #Backpack:GetChildren()
	if LocalPlayer.Character then
		for _, item in ipairs(LocalPlayer.Character:GetChildren()) do
			if item:IsA("Tool") then
				count = count + 1
			end
		end
	end
	return count
end

local function sellFish()
	statusLabel.Text = "💰 กำลังขายปลา..."
	statusLabel.TextColor3 = Color3.fromRGB(46, 204, 113)
	
	local sellArgs = { "SellFish" }
	SellRemote:FireServer(unpack(sellArgs))
	
	task.wait(0.5)
end

local function startAutoLoop()
	while isRunning do
		local countRan = 0
		
		while isRunning do
			local currentItems = getInventoryCount()
			
			if countRan >= 20 or currentItems >= MAX_BACKPACK_SIZE then
				break
			end
			
			countRan = countRan + 1
			statusLabel.Text = string.format("⚡ เสกอย่างไว... (%d/20)", countRan)
			statusLabel.TextColor3 = Color3.fromRGB(241, 196, 15)
			
			local spawnArgs = { true, "1" }
			CaughRemote:FireServer(unpack(spawnArgs))
			
			task.wait() 
		end
		
		if isRunning then
			sellFish()
		end
	end
end

toggleButton.MouseButton1Click:Connect(function()
	isRunning = not isRunning
	
	if isRunning then
		toggleButton.Text = "หยุดทำงาน"
		toggleButton.BackgroundColor3 = Color3.fromRGB(231, 76, 60)
		task.spawn(startAutoLoop)
	else
		toggleButton.Text = "กำลังหยุด & ขายปลา..."
		toggleButton.BackgroundColor3 = Color3.fromRGB(230, 126, 34)
		
		sellFish()
		
		statusLabel.Text = "สถานะ: ปิดการทำงานแล้ว"
		statusLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
		toggleButton.Text = "เริ่มทำงานอัตโนมัติ"
		toggleButton.BackgroundColor3 = Color3.fromRGB(46, 204, 113)
	end
end)
