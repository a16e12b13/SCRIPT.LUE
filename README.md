local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

--// Referências
local player = Players.LocalPlayer
local camera = workspace.CurrentCamera

--// =============================
--// SPEED BOOST (PULO) CONFIG - ORIGINAL
--// =============================
local function getHumanoid()
	local character = player.Character or player.CharacterAdded:Wait()
	return character:WaitForChild("Humanoid")
end

local humanoid = getHumanoid()
local baseWalkSpeed = humanoid.WalkSpeed
local speedBoost = 200
local speedSistemaAtivo = false

--// =============================
--// FLICK CAMERA SPEED CONFIG
--// =============================
local flickSpeedBoost = 420
local flickImpulse = 35
local flickSpeedThreshold = 14
local flickSpeedDuration = 0.45
local flickWindow = 0.35
local flickSpeedUntil = 0
local lastYaw = nil
local lastFlickDir = 0
local lastFlickTime = 0

--// =============================
--// IMPULSO (MOVIMENTO) CONFIG
--// =============================
local boostPower = 55
local cooldown = 0
local lastTick = 0
local impulsoAtivo = true

--// =============================
--// UI Setup
--// =============================

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "UnifiedGui"
screenGui.ResetOnSpawn = false
screenGui.Parent = player:WaitForChild("PlayerGui")

-- Speed System Button (Besty)
local speedButton = Instance.new("TextButton")
speedButton.Size = UDim2.new(0, 140, 0, 50)
speedButton.Position = UDim2.new(0.05, 0, 0.1, 0)
speedButton.BackgroundColor3 = Color3.fromRGB(255, 105, 180)
speedButton.TextColor3 = Color3.fromRGB(255, 255, 255)
speedButton.Font = Enum.Font.SourceSansBold
speedButton.TextSize = 18
speedButton.Text = "Besty: OFF"
speedButton.Parent = screenGui
speedButton.Active = true
speedButton.Draggable = true

local uiCornerSpeed = Instance.new("UICorner")
uiCornerSpeed.CornerRadius = UDim.new(0, 8)
uiCornerSpeed.Parent = speedButton

-- Impulso Button (Camera ❤️)
local impulsoButton = Instance.new("TextButton")
impulsoButton.Name = "ImpulsoButton"
impulsoButton.Parent = screenGui
impulsoButton.Size = UDim2.new(0, 140, 0, 50)
impulsoButton.Position = UDim2.new(0.05, 0, 0.22, 0)
impulsoButton.BackgroundColor3 = Color3.fromRGB(255, 105, 180)
impulsoButton.Text = "Camera ❤️: ON"
impulsoButton.TextColor3 = Color3.fromRGB(255, 255, 255)
impulsoButton.Font = Enum.Font.SourceSansBold
impulsoButton.TextSize = 18
impulsoButton.Active = true
impulsoButton.Draggable = true

local uiCornerImpulso = Instance.new("UICorner")
uiCornerImpulso.CornerRadius = UDim.new(0, 8)
uiCornerImpulso.Parent = impulsoButton

--// =============================
--// Funções de Atualização UI
--// =============================

local function actualizarSpeedButton()
	if speedSistemaAtivo then
		speedButton.Text = "Besty: ON"
		speedButton.BackgroundColor3 = Color3.fromRGB(255, 20, 147)
	else
		speedButton.Text = "Besty: OFF"
		speedButton.BackgroundColor3 = Color3.fromRGB(255, 105, 180)
	end
end

local function actualizarImpulsoButton()
	if impulsoAtivo then
		impulsoButton.Text = "Camera ❤️: ON"
		impulsoButton.BackgroundColor3 = Color3.fromRGB(255, 20, 147)
	else
		impulsoButton.Text = "Camera ❤️: OFF"
		impulsoButton.BackgroundColor3 = Color3.fromRGB(255, 105, 180)
	end
end

--// =============================
--// Toggle Systems
--// =============================

local function toggleSpeedSistema()
	speedSistemaAtivo = not speedSistemaAtivo
	actualizarSpeedButton()

	-- Reseta velocidade se DESATIVADO (igual al original)
	if not speedSistemaAtivo then
		humanoid.WalkSpeed = baseWalkSpeed
	end
end

speedButton.MouseButton1Click:Connect(toggleSpeedSistema)

impulsoButton.MouseButton1Click:Connect(function()
	impulsoAtivo = not impulsoAtivo
	if not impulsoAtivo then
		flickSpeedUntil = 0
		lastFlickDir = 0
		if not speedSistemaAtivo and humanoid then
			humanoid.WalkSpeed = baseWalkSpeed
		end
	end
	actualizarImpulsoButton()
end)

-- Tecla R = speed toggle
UserInputService.InputBegan:Connect(function(input, gameProcessed)
	if gameProcessed then return end
	if input.KeyCode == Enum.KeyCode.R then
		toggleSpeedSistema()
	end
end)

--// =============================
--// Speed Boost Logic (ORIGINAL)
--// =============================

local function conectarHumanoid(hum)
	hum.StateChanged:Connect(function(_, newState)
		if speedSistemaAtivo then
			if newState == Enum.HumanoidStateType.Jumping then
				hum.WalkSpeed = baseWalkSpeed + speedBoost
			elseif newState == Enum.HumanoidStateType.Landed then
				hum.WalkSpeed = baseWalkSpeed
			end
		end
	end)
end

conectarHumanoid(humanoid)

player.CharacterAdded:Connect(function(char)
	humanoid = char:WaitForChild("Humanoid")
	baseWalkSpeed = humanoid.WalkSpeed
	flickSpeedUntil = 0
	lastYaw = nil
	lastFlickDir = 0
	conectarHumanoid(humanoid)

	if not speedSistemaAtivo then
		humanoid.WalkSpeed = baseWalkSpeed
	end
end)

--// =============================
--// Camera Flick -> Boost Extra
--// =============================

local function angleDiff(a, b)
	return (a - b + math.pi) % (2 * math.pi) - math.pi
end

local function aplicarEmpujeFlick()
	if flickImpulse <= 0 then return end
	local character = player.Character
	local root = character and character:FindFirstChild("HumanoidRootPart")
	local hum = character and character:FindFirstChildOfClass("Humanoid")
	if not root or not hum then return end

	local moveDir = hum.MoveDirection
	if moveDir.Magnitude < 0.1 then
		local look = workspace.CurrentCamera.CFrame.LookVector
		moveDir = Vector3.new(look.X, 0, look.Z)
	end
	if moveDir.Magnitude > 0.01 then
		root.AssemblyLinearVelocity = root.AssemblyLinearVelocity + (moveDir.Unit * flickImpulse)
	end
end

RunService.RenderStepped:Connect(function(dt)
	if dt <= 0 then return end
	local cam = workspace.CurrentCamera
	if not cam then return end

	local _, yaw, _ = cam.CFrame:ToEulerAnglesYXZ()
	if lastYaw ~= nil then
		local deltaYaw = angleDiff(yaw, lastYaw)
		local angularSpeed = math.abs(deltaYaw) / dt

		if impulsoAtivo and angularSpeed >= flickSpeedThreshold then
			local dir = deltaYaw > 0 and 1 or -1
			local now = os.clock()

			if lastFlickDir ~= 0 and dir ~= lastFlickDir and (now - lastFlickTime) <= flickWindow then
				local yaEstabaActivo = now < flickSpeedUntil
				flickSpeedUntil = now + flickSpeedDuration
				lastFlickDir = 0
				if not yaEstabaActivo then
					aplicarEmpujeFlick()
				end
			else
				lastFlickDir = dir
				lastFlickTime = now
			end
		end
	end
	lastYaw = yaw

	if impulsoAtivo and humanoid and humanoid.Parent then
		if os.clock() < flickSpeedUntil then
			humanoid.WalkSpeed = baseWalkSpeed + flickSpeedBoost
		elseif not speedSistemaAtivo then
			humanoid.WalkSpeed = baseWalkSpeed
		end
	end
end)

--// =============================
--// Impulso Movement Logic
--// =============================

local function applyBoost(directionVector)
	if not impulsoAtivo then return end

	local character = player.Character
	if character and character:FindFirstChild("HumanoidRootPart") then
		local root = character.HumanoidRootPart
		local force = Vector3.new(directionVector.X, 0, directionVector.Z).Unit * boostPower
		root.Velocity = root.Velocity + force
	end
end

UserInputService.InputBegan:Connect(function(input, processed)
	if processed or not impulsoAtivo then return end
	if tick() - lastTick < cooldown then return end

	local camCF = camera.CFrame

	if input.KeyCode == Enum.KeyCode.A then
		applyBoost(-camCF.RightVector)
		lastTick = tick()
	elseif input.KeyCode == Enum.KeyCode.D then
		applyBoost(camCF.RightVector)
		lastTick = tick()
	elseif input.KeyCode == Enum.KeyCode.S then
		applyBoost(-camCF.LookVector)
		lastTick = tick()
	end
end)

-- Final UI refresh
actualizarSpeedButton()
actualizarImpulsoButton()
