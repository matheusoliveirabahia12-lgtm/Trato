-- DEBUG PANEL MOBILE - ROLES COLORIDAS
-- Painel: Beiçola do Luiz e Guilherme

local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

-- Remote
local RolesEvent = Instance.new("RemoteEvent")
RolesEvent.Name = "RolesEvent"
RolesEvent.Parent = ReplicatedStorage

-- Roles
local Roles = {}

local function assignRoles()
	local plrs = Players:GetPlayers()
	if #plrs < 3 then return end

	Roles = {}
	for _, p in ipairs(plrs) do
		Roles[p.UserId] = "Innocent"
	end

	local murderer = plrs[math.random(#plrs)]
	Roles[murderer.UserId] = "Murderer"

	local sheriff
	repeat
		sheriff = plrs[math.random(#plrs)]
	until sheriff ~= murderer

	Roles[sheriff.UserId] = "Sheriff"

	RolesEvent:FireAllClients(Roles)
end

Players.PlayerAdded:Connect(assignRoles)
Players.PlayerRemoving:Connect(assignRoles)

-- GUI
local function createPanel(player)
	local gui = Instance.new("ScreenGui")
	gui.IgnoreGuiInset = true
	gui.ResetOnSpawn = false
	gui.Parent = player:WaitForChild("PlayerGui")

	local ls = Instance.new("LocalScript")
	ls.Source = [[
		local Players = game:GetService("Players")
		local RS = game:GetService("ReplicatedStorage")
		local player = Players.LocalPlayer
		local RolesEvent = RS:WaitForChild("RolesEvent")

		local showRoles = false
		local showHitbox = false
		local rolesCache = {}

		-- FUNÇÃO NAME TAG
		local function clearTags()
			for _,plr in pairs(Players:GetPlayers()) do
				if plr.Character then
					local tag = plr.Character:FindFirstChild("RoleTag")
					if tag then tag:Destroy() end
				end
			end
		end

		local function applyTags()
			clearTags()
			for _,plr in pairs(Players:GetPlayers()) do
				if plr.Character and plr.Character:FindFirstChild("Head") then
					local role = rolesCache[plr.UserId]
					if role then
						local bb = Instance.new("BillboardGui")
						bb.Name = "RoleTag"
						bb.Size = UDim2.new(0,120,0,30)
						bb.StudsOffset = Vector3.new(0,2.5,0)
						bb.AlwaysOnTop = true
						bb.Parent = plr.Character

						local txt = Instance.new("TextLabel", bb)
						txt.Size = UDim2.new(1,0,1,0)
						txt.BackgroundTransparency = 1
						txt.Font = Enum.Font.GothamBold
						txt.TextScaled = true
						txt.Text = plr.Name

						if role == "Murderer" then
							txt.TextColor3 = Color3.fromRGB(255,0,0) -- 🔴
						elseif role == "Sheriff" then
							txt.TextColor3 = Color3.fromRGB(0,150,255) -- 🔵
						else
							txt.TextColor3 = Color3.fromRGB(0,255,0) -- 🟢
						end
					end
				end
			end
		end

		-- UI PRINCIPAL
		local main = Instance.new("Frame", script.Parent)
		main.Size = UDim2.new(0,320,0,360)
		main.Position = UDim2.new(0,15,1,-375)
		main.BackgroundColor3 = Color3.fromRGB(18,18,18)
		Instance.new("UICorner", main).CornerRadius = UDim.new(0,14)

		local title = Instance.new("TextLabel", main)
		title.Size = UDim2.new(1,0,0,50)
		title.BackgroundTransparency = 1
		title.Text = "Beiçola do Luiz e Guilherme"
		title.Font = Enum.Font.GothamBold
		title.TextSize = 16
		title.TextColor3 = Color3.new(1,1,1)

		local function createToggle(text, y, callback)
			local holder = Instance.new("Frame", main)
			holder.Size = UDim2.new(1,-20,0,50)
			holder.Position = UDim2.new(0,10,0,y)
			holder.BackgroundColor3 = Color3.fromRGB(30,30,30)
			Instance.new("UICorner", holder).CornerRadius = UDim.new(0,10)

			local lbl = Instance.new("TextLabel", holder)
			lbl.Text = text
			lbl.Font = Enum.Font.Gotham
			lbl.TextSize = 14
			lbl.TextXAlignment = Left
			lbl.TextColor3 = Color3.new(1,1,1)
			lbl.Size = UDim2.new(0.7,0,1,0)
			lbl.BackgroundTransparency = 1
			lbl.Position = UDim2.new(0,10,0,0)

			local btn = Instance.new("TextButton", holder)
			btn.Size = UDim2.new(0,60,0,26)
			btn.Position = UDim2.new(1,-70,0.5,-13)
			btn.Text = "OFF"
			btn.Font = Enum.Font.GothamBold
			btn.TextSize = 12
			btn.BackgroundColor3 = Color3.fromRGB(120,0,0)
			btn.TextColor3 = Color3.new(1,1,1)
			Instance.new("UICorner", btn).CornerRadius = UDim.new(1,0)

			local state = false
			btn.MouseButton1Click:Connect(function()
				state = not state
				btn.Text = state and "ON" or "OFF"
				btn.BackgroundColor3 = state and Color3.fromRGB(0,160,0) or Color3.fromRGB(120,0,0)
				callback(state)
			end)
		end

		RolesEvent.OnClientEvent:Connect(function(r)
			rolesCache = r
			if showRoles then
				applyTags()
			end
		end)

		createToggle("Mostrar Roles (Colorido)", 80, function(v)
			showRoles = v
			if v then
				applyTags()
			else
				clearTags()
			end
		end)

		createToggle("Mostrar Hitbox (Debug)", 140, function(v)
			showHitbox = v
			for _,plr in pairs(Players:GetPlayers()) do
				if plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then
					local old = plr.Character:FindFirstChild("DebugHitbox")
					if old then old:Destroy() end
					if v then
						local box = Instance.new("BoxHandleAdornment")
						box.Name = "DebugHitbox"
						box.Adornee = plr.Character.HumanoidRootPart
						box.Size = Vector3.new(4,6,4)
						box.AlwaysOnTop = true
						box.Transparency = 0.5
						box.Color3 = Color3.fromRGB(255,0,0)
						box.Parent = plr.Character
					end
				end
			end
		end)
	]]
	ls.Parent = gui
end

Players.PlayerAdded:Connect(createPanel)
