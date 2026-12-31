--[[ R15 打斗演出 V2：真实角色出演（动画和移动别人可见），假人仅自己可见 ]]
local ID = {
	walk  = 10921269718,
	fall  = 92502963732315,   -- 倒下
	combo = 104962316700738,  -- 连续拳击
	upper = 71731975526639,   -- 上勾拳
	kick  = 138408477594658,  -- 踢脸
	headless = 133390765855067, -- 无头（终结时播在被打的一方）
	-- 无敌少侠模式
	idle  = 108933593456838,  -- 静止待机
	fly1  = 101291673584393,
	fly2  = 125129098788936,
	hupper = 100338104133740, -- 上勾拳
	hfall = 135063506081236,  -- 倒下
	heavy   = 107763519173466, -- 重击
	slash   = 83509299779732,  -- 挥砍
	execute = 79775346797632,  -- 剑击杀
	gunpose = 93224350663272, -- 开枪模式：假人动作
	shoot   = 72650574575349, -- 开枪
	kjdance = 139302979952874, -- KJ：跳舞（末尾挥拳）
	kjfall  = 80829110700929, -- KJ：假人慢慢散架
	exec1 = 93919545288760,   -- 无敌少侠处决一
	exec2 = 136225300279527,  -- 处决二
	exec3 = 122710814843710,  -- 处决三
	grab  = 507770453,        -- 官方 point，暂代抓脖子
	slam  = 522635514,        -- 官方挥砍，暂代下砸
	punch = 522638767,        -- 官方突刺，暂代单拳
}
local KICK_DIST = 2    -- 踢脸时站位距离，踢不准就改这里
local KICK_HIT = 0.45  -- 踢中时刻（动画进度 0~1）

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local Debris = game:GetService("Debris")
local LP = Players.LocalPlayer
local camera = workspace.CurrentCamera

local GROUND_EXTRA = 0 -- 倒地时额外抬高，还陷地就改成 0.3

-- 身体最低点（不算头，无头动画会把头挪走）
local function lowest(model)
	local low = math.huge
	for _, p in ipairs(model:GetChildren()) do
		if p:IsA("BasePart") and p.Name ~= "Head" and p.Name ~= "HumanoidRootPart" then
			local c, z = p.CFrame, p.Size
			local half = (math.abs(c.RightVector.Y) * z.X + math.abs(c.UpVector.Y) * z.Y
				+ math.abs(c.LookVector.Y) * z.Z) / 2
			low = math.min(low, p.Position.Y - half)
		end
	end
	return low
end

local KILL_BACK, KILL_UP = 1.8, 2 -- 扑打时离假人脸的距离/高度
local hero = false
local heroLow = false -- 低空版少侠
local LOW_SCALE = 0.2 -- 低空高度比例，越小飞得越低
local sword = false
local smash = false
local gunMode = false
local finisher = 0 -- 0=关
local FINISHERS = {"粉碎重拳", "大风车", "天降重击", "锁喉踢头", "疯狂打脸", "终极连招",
	"来回抡摔", "旋风飞踢", "瞬影冲刺", "空中抛接",
	"龙卷升天", "地面拖行", "雷霆裁决", "气功冲击波", "KJ模式", "格斗模式", "少侠处决", "终极决战"}
local KJ_FALL_SPEED = 0.5 -- 散架动画倍速，越小越慢
local KJ_DIST = 3.5       -- 两人距离
local KJ_PUSH = 140       -- 击飞距离
local EXEC_DIST = 1.8 -- 处决时离假人头的距离
local EXEC2_BACK = 1.5 -- 第二段处决时向后退的距离
local EXEC2_PITCH = 20 -- 第二段处决时身体朝假人头下压的角度
local EXEC_UP = 0     -- 处决时高度微调
local deathEnabled = true -- 演出结束后是否死亡
local GUN_DIST = 14    -- 两人距离
local GUN_HIT = 0.35   -- 子弹射出时刻（开枪动画进度 0~1）
local GUN_PUSH = 8     -- 中枪后向前飞出的距离
local SMASH_COUNT = 10 -- 砸头次数
local SWORD_HIT = 0.45 -- 剑砍到的时刻（动画进度 0~1）
local SWORD_DIST = 2.5 -- 击杀时离假人头的距离
local FLY_SPEED = 130 -- 飞行速度
local FLY_TILT = -65  -- 飞行时身体前倾角度；飞行动画自带平躺就改成 0
local mode, playing, token = 1, false, 0
local folder, actors, conns, restore = nil, {}, {}, {}

local PVP_RANGE = 5   -- 联机触发距离（钉子）
local PVP_DELAY = 0.5 -- 进入距离后多久开始（秒）
local pvpEnabled, pvpTarget, pvpArmed = false, nil, true
local lastGroundY = nil
local noCollisionEnabled, originalCanCollide = false, {}
local dummyVisible = true

local function makeDummy()
	local d = Instance.new("HumanoidDescription")
	d.Torso, d.RightArm, d.LeftArm = 86500008, 86500036, 86500054
	d.LeftLeg, d.RightLeg = 86500064, 86500078
	local gray = Color3.fromRGB(175, 175, 180)
	for _, p in ipairs({"HeadColor","TorsoColor","LeftArmColor","RightArmColor","LeftLegColor","RightLegColor"}) do
		d[p] = gray
	end
	local ok, m = pcall(function()
		return Players:CreateHumanoidModelFromDescription(d, Enum.HumanoidRigType.R15)
	end)
	if not ok then
		ok, m = pcall(function()
			return Players:CreateHumanoidModelFromDescriptionAsync(d, Enum.HumanoidRigType.R15)
		end)
	end
	if not ok then warn("假人生成失败：", m) return nil end
	return m
end

local function applyDummyVisibility()
	for _, a in ipairs(actors) do
		if a.dummy and a.model then
			for _, v in ipairs(a.model:GetDescendants()) do
				if v:IsA("BasePart") or v:IsA("Decal") then
					v.LocalTransparencyModifier = dummyVisible and 0 or 1
				end
			end
		end
	end
end

-- 只有无敌少侠模式真正生效时，才用它的站立动画
local function heroActive()
	return hero and not sword and not smash and not gunMode and finisher == 0
end

local function newActor(model, isDummy)
	local hum = model:FindFirstChildOfClass("Humanoid")
	local root = model:FindFirstChild("HumanoidRootPart")
	local animator = hum:FindFirstChildOfClass("Animator") or Instance.new("Animator", hum)
	local a = {model = model, root = root, hum = hum, dummy = isDummy, tracks = {}, joints = {},
		h = hum.HipHeight + root.Size.Y / 2}
	if isDummy then
		local s = model:FindFirstChild("Animate")
		if s then s:Destroy() end
		hum.DisplayDistanceType = Enum.HumanoidDisplayDistanceType.None
		hum.RequiresNeck = false
		hum.EvaluateStateMachine = false
		for _, v in ipairs(model:GetDescendants()) do
			if v:IsA("BasePart") then v.Anchored, v.CanCollide = (v == root), false end
			if v:IsA("Motor6D") or v:IsA("AnimationConstraint") then a.joints[v.Name] = v end
		end
		model.Parent = folder
	end
	a.cf = root.CFrame
	for name, id in pairs(ID) do
		local anim = Instance.new("Animation")
		anim.AnimationId = "rbxassetid://" .. id
		local ok, track = pcall(function() return animator:LoadAnimation(anim) end)
		if ok then
			track.Priority = Enum.AnimationPriority.Action4
			track.Looped = (name == "walk" or name == "headless" or name == "idle"
				or name == "fly1" or name == "fly2")
			a.tracks[name] = track
		else
			warn("动画加载失败：", name, track)
		end
	end
	-- 其他模式保留原本的站立动画：玩家用自己的，假人用官方默认
	if not heroActive() then
		local id = "rbxassetid://507766388"
		local an = model:FindFirstChild("Animate")
		local idle = an and an:FindFirstChild("idle")
		local own = idle and idle:FindFirstChildOfClass("Animation")
		if own then id = own.AnimationId end
		local anim = Instance.new("Animation")
		anim.AnimationId = id
		local ok, track = pcall(function() return animator:LoadAnimation(anim) end)
		if ok then
			track.Priority = Enum.AnimationPriority.Idle
			track.Looped = true
			track:Play()
			a.base = track -- 垫在最底层，出招动画盖在上面
		end
	end
	table.insert(actors, a)
	if isDummy then applyDummyVisibility() end
	return a
end

local function stopAnims(a)
	for _, t in pairs(a.tracks) do t:Stop(0.15) end
end

-- 返回时长；加载不出来返回 nil
local function anim(a, name)
	stopAnims(a)
	a.pose = nil
	if name == "idle" and not heroActive() then return nil end
	local t = a.tracks[name]
	if not t or t.Length <= 0 then return nil end
	t:Play(0.1)
	return t.Length, t
end

local function alive(my) return token == my end

local function wait_(my, s)
	local e = 0
	while e < s and alive(my) do e += RunService.Heartbeat:Wait() end
	return alive(my)
end

local function move(my, list, dur)
	local from = {}
	for i, m in ipairs(list) do from[i] = m[1].cf end
	local e = 0
	repeat
		e += RunService.Heartbeat:Wait()
		if not alive(my) then return false end
		local k = math.min(e / dur, 1)
		for i, m in ipairs(list) do m[1].cf = from[i]:Lerp(m[2], k) end
	until k >= 1
	return true
end

local function walk(my, a, goal, dur)
	anim(a, "walk")
	local ok = move(my, {{a, goal}}, dur)
	if ok then stopAnims(a) end
	return ok
end

local function impact(pos, big)
	for _ = 1, big and 18 or 4 do
		local p = Instance.new("Part")
		p.Size = Vector3.one * (big and 0.35 or 0.18)
		p.Position, p.CanCollide = pos, true
		p.Color = big and Color3.fromRGB(175, 175, 180) or Color3.fromRGB(255, 220, 90)
		p.AssemblyLinearVelocity = Vector3.new(math.random(-12,12), math.random(8,20), math.random(-12,12))
		p.Parent = folder
		Debris:AddItem(p, 2)
	end
	local s = Instance.new("Sound")
	s.SoundId = "rbxasset://sounds/action_jump_land.mp3"
	s.Volume = big and 2 or 1
	s.Parent = folder
	s:Play()
	Debris:AddItem(s, 2)
end

local function cleanup(dead)
	token += 1
	playing = false
	for _, c in ipairs(conns) do c:Disconnect() end
	for _, a in ipairs(actors) do
		stopAnims(a)
		if a.base then a.base:Stop() end
	end
	if dead ~= true then
		for _, f in ipairs(restore) do pcall(f) end
	end
	RunService:UnbindFromRenderStep("R15Cine2")
	if folder then folder:Destroy() end
	folder, actors, conns, restore = nil, {}, {}, {}
	camera.CameraType = Enum.CameraType.Custom
	local c = LP.Character
	camera.CameraSubject = c and c:FindFirstChildOfClass("Humanoid")
end

local function play(target)
	if playing then return end
	cleanup()
	playing = true
	local my = token

	local char = LP.Character
	local hum = char and char:FindFirstChildOfClass("Humanoid")
	local hrp = char and char:FindFirstChild("HumanoidRootPart")
	if not hrp or not hum or hum.RigType ~= Enum.HumanoidRigType.R15 then
		warn("你的角色必须是 R15") playing = false return
	end

	-- 联机：先原地定住，让双方看到的位置追上，再用两人位置算同一个场地
	local pvpF, center
	if target then
		local ws, jp, jh = hum.WalkSpeed, hum.JumpPower, hum.JumpHeight
		hum.WalkSpeed, hum.JumpPower, hum.JumpHeight = 0, 0, 0
		table.insert(restore, function()
			hum.WalkSpeed, hum.JumpPower, hum.JumpHeight = ws, jp, jh
		end)
		hrp.AssemblyLinearVelocity = Vector3.zero
		if not wait_(my, PVP_DELAY - 0.15) then return end
		local other = target.Character and target.Character:FindFirstChild("HumanoidRootPart")
		if not other then cleanup() return end
		local aPos, vPos = hrp.Position, other.Position
		if mode == 2 then aPos, vPos = vPos, aPos end
		local d = (vPos - aPos) * Vector3.new(1, 0, 1)
		pvpF = d.Magnitude > 0.01 and d.Unit or Vector3.new(0, 0, -1)
		center = (aPos + vPos) / 2 + pvpF -- 打手在 -3，挨打在 +3
		if not wait_(my, 0.15) then return end
	end

	local model = makeDummy()
	if not alive(my) then return end
	if not model then playing = false return end

	folder = Instance.new("Folder")
	folder.Name = "R15Cutscene"
	folder.Parent = workspace

	-- 暂停默认动画脚本，结束后恢复
	local animate = char:FindFirstChild("Animate")
	if animate then animate.Disabled = true end
	for _, t in ipairs(hum:GetPlayingAnimationTracks()) do t:Stop(0) end
	local start = hrp.CFrame
	hum.PlatformStand = true
	table.insert(restore, function()
		hum.PlatformStand = false
		if animate then animate.Disabled = false end
		hrp.CFrame = start
		hrp.AssemblyLinearVelocity = Vector3.zero
		hum:ChangeState(Enum.HumanoidStateType.GettingUp)
	end)

	local F = pvpF or start.LookVector * Vector3.new(1, 0, 1)
	F = F.Magnitude > 0.01 and F.Unit or Vector3.new(0, 0, -1)
	local S = F:Cross(Vector3.yAxis)
	center = center or start.Position

	-- 排除所有玩家，只认能站的实体地面
	local ignore = {folder}
	for _, plr in ipairs(Players:GetPlayers()) do
		if plr.Character then table.insert(ignore, plr.Character) end
	end
	local params = RaycastParams.new()
	params.FilterType = Enum.RaycastFilterType.Exclude
	params.FilterDescendantsInstances = ignore
	params.RespectCanCollide = true
	local ray = workspace:Raycast(center + Vector3.new(0, 3, 0), Vector3.new(0, -500, 0), params)
	local groundY = center.Y - 3
	if ray and center.Y - ray.Position.Y < 30 then
		groundY = ray.Position.Y
	elseif lastGroundY then
		groundY = lastGroundY
	end
	local O = Vector3.new(center.X, groundY, center.Z)

	local me, npc = newActor(char, false), newActor(model, true)
	local A, V = me, npc
	-- 单人挥剑模式固定由你持剑；联机仍按双方模式分配
	if mode == 2 then A, V = npc, me end

	-- 挥剑模式当假人：把剑复制给进攻的假人，你自己的剑先藏起来
	if sword and mode == 2 then
		local src = target and target.Character or char
		local held, other = {}, {}
		for _, acc in ipairs(src:GetChildren()) do
			local handle = acc:IsA("Accessory") and acc:FindFirstChild("Handle")
			if handle then
				local joint = handle:FindFirstChildWhichIsA("JointInstance")
				local rigid = handle:FindFirstChildWhichIsA("RigidConstraint")
				local part
				if joint then
					part = joint.Part0 == handle and joint.Part1 or joint.Part0
				elseif rigid and rigid.Attachment0 and rigid.Attachment1 then
					part = rigid.Attachment0.Parent == handle and rigid.Attachment1.Parent or rigid.Attachment0.Parent
				end
				if part and part.Name ~= "Head" then
					table.insert(part.Name:find("Hand") and held or other, {acc, handle, part})
				end
			end
		end
		for _, item in ipairs(#held > 0 and held or other) do
			local acc, handle, part = table.unpack(item)
			local limb = model:FindFirstChild(part.Name)
			if limb then
				local offset = part.CFrame:ToObjectSpace(handle.CFrame)
				acc.Archivable, handle.Archivable = true, true
				local copy = acc:Clone()
				local h = copy.Handle
				for _, v in ipairs(h:GetDescendants()) do
					if v:IsA("JointInstance") or v:IsA("RigidConstraint") or v:IsA("WeldConstraint") then v:Destroy() end
				end
				h.Anchored, h.CanCollide, h.Massless = false, false, true
				h.CFrame = limb.CFrame * offset
				local w = Instance.new("Weld")
				w.Part0, w.Part1, w.C0, w.Parent = limb, h, offset, h
				copy.Parent = model
				if src == char then
					local old = handle.Transparency
					handle.Transparency = 1
					table.insert(restore, function() handle.Transparency = old end)
				end
			end
		end
		applyDummyVisibility()
	end

	local function at(a, along, dir, pitch, y)
		local p = O + F * along + Vector3.new(0, y or a.h, 0)
		return CFrame.lookAt(p, p + dir) * CFrame.Angles(math.rad(pitch or 0), 0, 0)
	end
	A.cf, V.cf = at(A, -4, F), at(V, 2, -F)

	local collide = {}
	for _, v in ipairs(char:GetDescendants()) do
		if v:IsA("BasePart") then collide[v] = v.CanCollide end
	end
	table.insert(restore, function()
		for part, old in pairs(collide) do part.CanCollide = old end
	end)

	-- 坏坐标、飞太远、钻到地下，一律拦住
	local function protect(a)
		local bad = false
		for _, n in ipairs({a.cf:GetComponents()}) do
			if n ~= n or math.abs(n) == math.huge then bad = true end
		end
		if bad or (a.cf.Position - O).Magnitude > 200 then
			a.cf = a.good or CFrame.lookAt(O + Vector3.new(0, a.h, 0), O + Vector3.new(0, a.h, 0) + F)
		end
		local y = a.cf.Position.Y
		if y < O.Y + 0.5 then a.cf += Vector3.new(0, O.Y + 0.5 - y, 0) end
		a.good = a.cf
	end

	local function apply()
		for _, a in ipairs(actors) do
			protect(a)
			if a.lockLift then
				a.lift = a.lockLift
			else
				local offset = lowest(a.model) - a.root.Position.Y
				local need = O.Y + GROUND_EXTRA - (a.cf.Position.Y + offset)
				if a.grounded then
					a.lift = math.max(0, need)
				elseif heroActive() and need > 0.5 then
					a.lift = need
				else
					a.lift = 0
				end
			end
			a.root.CFrame = a.cf + Vector3.new(0, a.lift, 0)
			a.root.AssemblyLinearVelocity = Vector3.zero
			a.root.AssemblyAngularVelocity = Vector3.zero
		end
	end
	table.insert(conns, RunService.Stepped:Connect(function()
		-- 关掉真身碰撞，防止和地面、假人互相顶
		for _, a in ipairs(actors) do
			if not a.dummy then
				for part in pairs(collide) do part.CanCollide = false end
			end
		end
		apply()
	end))
	table.insert(conns, RunService.Heartbeat:Connect(apply))

	local camDir = S
	local camFollow = false -- true 时镜头只追被击飞的一方
	camera.CameraType = Enum.CameraType.Scriptable
	RunService:BindToRenderStep("R15Cine2", Enum.RenderPriority.Camera.Value + 1, function(dt)
		local pv = V.root.Position
		local pa = camFollow and pv or A.root.Position
		local mid = (pa + pv) / 2
		local dist = math.clamp((pa - pv).Magnitude * 0.9 + 11, 12, 48)
		local want = CFrame.lookAt(mid + camDir * dist + Vector3.new(0, 4, 0), mid)
		camera.CFrame = camera.CFrame:Lerp(want, 1 - math.exp(-9 * dt))
	end)

	-- 等动画加载（最多 4 秒）
	local e = 0
	while finisher ~= 15 and e < 4 and alive(my) do
		local ready = true
		for _, a in ipairs(actors) do
			for _, t in pairs(a.tracks) do if t.Length <= 0 then ready = false end end
		end
		if ready then break end
		e += RunService.Heartbeat:Wait()
	end
	if not alive(my) then return end
	for name, t in pairs(finisher ~= 15 and me.tracks or {}) do
		if t.Length <= 0 then warn("这个动画加载不出来（可能没权限）：", name, ID[name]) end
	end

	local killed = false -- 真身是否真的死了
	local function die(v)
		if not deathEnabled then return end
		if not v.dummy then killed = true end
		stopAnims(v)
		if v.base then v.base:Stop() end
		table.remove(actors, table.find(actors, v)) -- 停止控制死者
		if v.dummy then
			for _, p in ipairs(v.model:GetDescendants()) do
				if p:IsA("BasePart") then p.Anchored, p.CanCollide = false, p.Name ~= "HumanoidRootPart" end
			end
			for _, j in pairs(v.joints) do j:Destroy() end
		else
			-- 真身死亡：不再传送回原位
			restore = {}
			v.hum.PlatformStand = false
			v.hum.Health = 0
			v.model:BreakJoints()
		end
	end

	if finisher > 0 then
		local up = Vector3.yAxis
		local function spot(a, x) return O + F * x + up * a.h end
		local function stand(a, x, dir) local p = spot(a, x) return CFrame.lookAt(p, p + dir) end

		-- 假人崩成零件；对方是真人时只正常死亡
		local function shatter(push)
			if not deathEnabled then -- 关了死亡：只打倒在地
				impact(V.model.Head.Position, true)
				V.grounded = true
				local p = spot(V, 5)
				move(my, {{V, CFrame.lookAt(p, p - F) * CFrame.Angles(math.rad(90), 0, 0)}}, 0.25)
				return
			end
			local pos = V.model.Head.Position
			impact(pos, true)
			local wasDummy = V.dummy
			die(V)
			if wasDummy then
				for _, p in ipairs(V.model:GetDescendants()) do
					if p:IsA("BasePart") then
						p.AssemblyLinearVelocity = push + Vector3.new(math.random(-25, 25), math.random(15, 40), math.random(-25, 25))
						p.AssemblyAngularVelocity = Vector3.new(math.random(-12, 12), math.random(-12, 12), math.random(-12, 12))
					end
				end
			end
		end

		local function punchHit(name, delay)
			anim(A, name)
			if not wait_(my, delay) then return false end
			local base = V.cf
			local head = V.model.Head.Position
			impact(head)
			if not move(my, {{V, base * CFrame.new(0, 0, 0.8) * CFrame.Angles(math.rad(25), 0, 0)}}, 0.08) then return false end
			return move(my, {{V, base}}, 0.14)
		end

			-- 完整播完一段动画；直接加载不出来就按表情播
			local function playFull(name)
				stopAnims(A)
				local t = A.tracks[name]
				if t then
					t.Looped = false
					t:Play(0.1)
				end
				local waited = 0
				while t and t.Length <= 0 and waited < 1.5 do
					waited += RunService.Heartbeat:Wait()
					if not alive(my) then return false end
				end
				if not t or t.Length <= 0 then
					local ok, success, track = pcall(function()
						return A.hum:PlayEmoteAndGetAnimTrackById(ID[name])
					end)
					if not alive(my) then return false end
					if not (ok and success and track) then
						warn("处决动画播放失败：", name, ID[name])
						return true
					end
					t = track
					A.tracks[name .. "Emote"] = track
				end
				local e = 0
				while true do
					local dt = RunService.Heartbeat:Wait()
					if not alive(my) then return false end
					e += dt
					if t.Length > 0 then
						if t.TimePosition >= t.Length - 0.1 or (not t.IsPlaying and e > 0.3) or e > t.Length + 2 then break end
					elseif e > 3 then
						break
					end
				end
				impact(V.model.Head.Position)
				return true
			end

		-- 走到头边，连播三段处决
		local function executeOn()
			-- 走到头边，连播三段处决
			V.lockLift = V.lift
			local head = V.model.Head.Position
			local back = (A.cf.Position - head) * Vector3.new(1, 0, 1)
			back = back.Magnitude > 0.1 and back.Unit or -F
			local at = Vector3.new(head.X, O.Y + A.h + EXEC_UP, head.Z) + back * EXEC_DIST
			local goal = CFrame.lookAt(at, at - back)
			if not walk(my, A, goal, 1) then return end
			camDir = back:Cross(up)
			for _, name in ipairs({"exec1", "exec2", "exec3"}) do
				-- 第二段动画自带前移，先往后退；第三段回到原位
				A.cf = name == "exec2"
					and (goal + back * EXEC2_BACK) * CFrame.Angles(math.rad(-EXEC2_PITCH), 0, 0)
					or goal
				if not playFull(name) then return end
			end
			return true
		end

		if finisher == 18 then
			local function flat(v, d)
				v = v * Vector3.new(1, 0, 1)
				return v.Magnitude > 0.1 and v.Unit or d or F
			end
			local function face(p, q) return CFrame.lookAt(p, p + flat(q - p)) end
			local function ground(a, p) return Vector3.new(p.X, O.Y + a.h, p.Z) end
			local function tilt(x, y, z) return CFrame.Angles(math.rad(x), math.rad(y or 0), math.rad(z or 0)) end
			local function cam(angle) camDir = CFrame.Angles(0, math.rad(angle), 0):VectorToWorldSpace(S) end
			local function ring(pos, size)
				local r = Instance.new("Part")
				r.Shape, r.Material = Enum.PartType.Ball, Enum.Material.ForceField
				r.Anchored, r.CanCollide, r.CanQuery = true, false, false
				r.Size, r.Position, r.Parent = Vector3.one, pos, folder
				game:GetService("TweenService"):Create(r, TweenInfo.new(0.35),
					{Size = Vector3.one * size, Transparency = 1}):Play()
				Debris:AddItem(r, 0.4)
			end
			local function hitFx(a, size)
				local p = a.model.Head.Position
				impact(p)
				ring(p, size or 6)
			end
			local function close(x, y, turn, dist)
				local yp = ground(y, y.cf.Position)
				local d = CFrame.Angles(0, math.rad(turn), 0):VectorToWorldSpace(flat(x.cf.Position - yp, -F))
				local xp = ground(x, yp + d * (dist or 2.5))
				anim(x, "walk")
				return move(my, {{x, face(xp, yp)}, {y, face(yp, xp)}}, 0.14)
			end
			-- kind: hit / block / back / side / duck / flip
			local function strike(x, y, name, kind, side)
				local len = anim(x, name) or 0.6
				if not wait_(my, name == "kick" and math.min(len * KICK_HIT, 0.45) or 0.13) then return false end
				local base = y.cf
				if kind == "back" then
					if not move(my, {{y, base * CFrame.new(0, 0, 4) * tilt(25)}}, 0.1) then return false end
				elseif kind == "side" then
					if not move(my, {{y, base * CFrame.new(3.5 * side, 0, 0) * tilt(0, 0, -30 * side)}}, 0.1) then return false end
				elseif kind == "duck" then
					if not move(my, {{y, base * CFrame.new(0, -0.9, 0) * tilt(-65)}}, 0.09) then return false end
				elseif kind == "flip" then
					-- 空翻越过对手
					local to = ground(y, x.cf.Position - x.cf.LookVector * 3.5)
					local from, e = base.Position, 0
					repeat
						e += RunService.Heartbeat:Wait()
						if not alive(my) then return false end
						local k = math.min(e / 0.32, 1)
						local p = from:Lerp(to, k) + up * math.sin(k * math.pi) * 6
						y.cf = face(p, x.cf.Position) * tilt(360 * k)
					until k >= 1
					x.cf = face(x.cf.Position, to)
				else
					hitFx(y)
					local push = kind == "block" and 0.8 or 1.8
					local lean = kind == "block" and 8 or 30
					if not move(my, {{y, base * CFrame.new(0, 0, push) * tilt(lean, 22 * side, 8 * side)}}, 0.07) then return false end
				end
				return move(my, {{y, face(ground(y, y.cf.Position), x.cf.Position)}}, 0.09)
			end
			local function rounds(list)
				for i, r in ipairs(list) do
					local x, y = A, V
					if r[1] == 2 then x, y = V, A end
					if not close(x, y, r[4]) then return false end
					if not strike(x, y, r[2], r[3], i % 2 == 0 and 1 or -1) then return false end
				end
				return true
			end
			-- 弧线飞行
			local function arc(a, goal, height, dur, spins)
				local from, rot, e = a.cf.Position, a.cf.Rotation, 0
				repeat
					e += RunService.Heartbeat:Wait()
					if not alive(my) then return false end
					local k = math.min(e / dur, 1)
					local p = from:Lerp(goal.Position, k) + up * math.sin(k * math.pi) * height
					local r = spins and rot * tilt(360 * spins * k) or rot:Lerp(goal.Rotation, k)
					a.cf = CFrame.new(p) * r
				until k >= 1
				a.cf = goal
				return true
			end

			-- 第一幕：对峙、两次对冲
			A.cf, V.cf = face(spot(A, -12), O), face(spot(V, 12), O)
			anim(A, "idle") anim(V, "idle")
			cam(0)
			if not wait_(my, 2) then return end
			for i = 1, 2 do
				anim(A, "fly1") anim(V, "fly1")
				if not move(my, {{A, stand(A, -1.4, F)}, {V, stand(V, 1.4, -F)}}, 0.18) then return end
				anim(A, "combo") anim(V, "combo")
				ring(O + up * A.h, 20)
				impact(O + up * A.h, true)
				if not wait_(my, 0.45) then return end
				if not move(my, {{A, stand(A, -10, F)}, {V, stand(V, 10, -F)}}, 0.25) then return end
				cam(i == 1 and 35 or -35)
				if not wait_(my, 0.35) then return end
			end

			-- 第二幕：地面高速攻防
			if not rounds({
				{1,"punch","block",0}, {2,"punch","side",0}, {1,"kick","duck",30}, {2,"upper","back",0},
				{1,"punch","hit",-50}, {1,"kick","block",0}, {2,"punch","hit",40}, {2,"kick","flip",0},
				{1,"upper","side",60}, {2,"punch","duck",0}, {1,"kick","hit",-70}, {2,"hupper","flip",0},
				{1,"punch","hit",0}, {1,"punch","hit",45},
			}) then return end

			-- 第三幕：假人反扑连打，玩家闪开后一脚扫飞
			cam(-50)
			if not close(V, A, 0, 2.4) then return end
			anim(V, "combo")
			for i = 1, 6 do
				if not wait_(my, 0.13) then return end
				hitFx(A, 4)
				local step = V.cf.LookVector * 1.1
				local base = A.cf
				if not move(my, {{A, base * tilt(14, i % 2 == 0 and 16 or -16) + step}, {V, V.cf + step}}, 0.06) then return end
				A.cf = base + step
			end
			if not strike(V, A, "upper", "side", 1) then return end
			if not close(A, V, 40) then return end
			local klen = anim(A, "kick") or 0.8
			if not wait_(my, math.min(klen * KICK_HIT, 0.45)) then return end
			hitFx(V, 16)
			local away = flat(V.cf.Position - A.cf.Position)
			local farPos = ground(V, V.cf.Position + away * 16)
			if not arc(V, face(farPos, A.cf.Position), 5, 0.45, 2) then return end
			impact(farPos, true)

			-- 第四幕：追击升空
			cam(20)
			anim(A, "fly1")
			if not arc(A, face(ground(A, farPos - away * 2.2), farPos), 3, 0.25) then return end
			anim(A, "hupper")
			if not wait_(my, 0.25) then return end
			hitFx(V, 14)
			local sky = O + up * 32
			anim(V, "fly2")
			if not arc(V, face(sky + F * 3, sky), 6, 0.4, 1) then return end
			anim(A, "fly2")
			if not arc(A, face(sky - F * 3, sky), 6, 0.35) then return end
			if not wait_(my, 0.5) then return end

			-- 空中多角度对撞
			for i = 1, 9 do
				local d = CFrame.Angles(0, math.rad(i * 110), 0):VectorToWorldSpace(F)
				local c = sky + up * ((i % 3) * 4 - 4) + d * 5
				anim(A, i % 2 == 0 and "fly1" or "fly2") anim(V, i % 2 == 0 and "fly2" or "fly1")
				if not move(my, {{A, face(c - d * 1.4, c)}, {V, face(c + d * 1.4, c)}}, 0.16) then return end
				local x, y = A, V
				if i % 3 == 0 then x, y = V, A end
				anim(x, ({"punch", "kick", "upper"})[i % 3 + 1])
				if not wait_(my, 0.14) then return end
				hitFx(y, 10)
				if not move(my, {{y, y.cf * CFrame.new(0, 0, 5) * tilt(40, 20)}, {x, x.cf * CFrame.new(0, 0, 2)}}, 0.12) then return end
				if i % 3 == 0 then cam(i * 30) end
			end

			-- 第五幕：上勾拳后从更高处砸下
			cam(0)
			anim(A, "fly1") anim(V, "idle")
			if not move(my, {{V, face(sky + F * 2, sky)}, {A, face(sky - F * 0.5, sky + F * 2)}}, 0.3) then return end
			anim(A, "hupper")
			if not wait_(my, 0.3) then return end
			hitFx(V, 16)
			if not arc(V, face(sky + F * 2 + up * 16, sky) * tilt(60), 0, 0.35, 1) then return end
			anim(A, "fly2")
			if not arc(A, face(sky + up * 22, sky + F * 2 + up * 22), 0, 0.25) then return end
			anim(A, "slam")
			if not wait_(my, 0.2) then return end
			hitFx(V, 14)
			V.grounded = true
			local crater = O + F * 4 + up * 0.8
			if not move(my, {{V, CFrame.lookAt(crater, crater - F) * tilt(90)}}, 0.18) then return end
			ring(crater, 36)
			impact(crater, true)
			anim(A, "fly1")
			if not arc(A, face(ground(A, O + F * 1), crater), 4, 0.4) then return end
			if not wait_(my, 0.8) then return end

			-- 第六幕：抓头砸地
			V.grounded = false
			anim(V, "idle")
			local standing = ground(V, O + F * 4)
			if not move(my, {{V, face(standing, A.cf.Position)}}, 0.3) then return end
			local headOff = V.root.CFrame:PointToObjectSpace(V.model.Head.Position)
			local function holding(y, pitch)
				local p = O + F * 3.2
				local rot = CFrame.lookAt(p, p - F).Rotation * tilt(pitch)
				return rot + (p + up * y - rot:VectorToWorldSpace(headOff))
			end
			local upright = stand(A, 1, F)
			local bent = (upright + up * -1.3) * tilt(-50)
			cam(25)
			local _, grab = anim(A, "grab")
			if grab then grab.Looped = true end
			if not move(my, {{A, upright}, {V, holding(A.h + 1.3, -20)}}, 0.35) then return end
			if not wait_(my, 0.6) then return end
			for i = 1, 6 do
				if i == 6 and not wait_(my, 0.6) then return end
				if not move(my, {{A, bent}, {V, holding(0.6, -88)}}, 0.1) then return end
				local p = O + F * 3.2 + up * 0.4
				impact(p, i == 6)
				ring(p, i == 6 and 30 or 9)
				if not wait_(my, 0.08) then return end
				if i < 6 and not move(my, {{A, upright}, {V, holding(A.h + 1.3, -20)}}, 0.18) then return end
			end
			if grab then grab.Looped = false end

			-- 第七幕：假人挣扎起身做最后反击
			cam(-30)
			if not move(my, {{A, stand(A, -5, F)}}, 0.3) then return end
			anim(A, "idle")
			if not wait_(my, 1) then return end
			if not move(my, {{V, face(ground(V, O + F * 5), A.cf.Position)}}, 0.8) then return end
			if not rounds({
				{2,"combo","side",0}, {2,"kick","duck",35}, {2,"hupper","flip",0}, {1,"kick","hit",0},
				{2,"punch","block",-30}, {1,"upper","hit",30}, {1,"punch","hit",-60}, {1,"kick","hit",60},
			}) then return end

			-- 终结连打：越打越快，最后慢动作上勾拳
			cam(0)
			if not close(A, V, 0, 2.3) then return end
			local _, combo = anim(A, "combo")
			if combo then
				combo.Looped = true
				combo:AdjustSpeed(1.8)
			end
			for i = 1, 18 do
				if not wait_(my, math.max(0.14 - i * 0.005, 0.05)) then return end
				hitFx(V, 3 + i * 0.4)
				local step = A.cf.LookVector * 0.3
				local base = V.cf
				if not move(my, {{V, base * tilt(16, i % 2 == 0 and 20 or -20) + step}, {A, A.cf + step}}, 0.04) then return end
				V.cf = base + step
			end
			if combo then combo.Looped = false end
			local _, last = anim(A, "hupper")
			if last then last:AdjustSpeed(0.35) end
			if not wait_(my, 0.8) then return end
			if last then last:AdjustSpeed(1.5) end
			if not wait_(my, 0.2) then return end
			hitFx(V, 30)
			impact(V.model.Head.Position, true)
			away = flat(V.cf.Position - A.cf.Position)
			local fallPos = ground(V, V.cf.Position + away * 9)
			if not arc(V, face(fallPos, A.cf.Position), 9, 0.9) then return end

			-- 击杀动画：倒下后三段处决
			V.grounded = true
			local flen, fall = anim(V, "hfall")
			if fall then
				task.delay(math.max(flen - 0.1, 0.1), function()
					if alive(my) then fall:AdjustSpeed(0) end
				end)
			else
				flen = 0.5
				if not move(my, {{V, V.cf * CFrame.new(0, 0.7 - V.h, 0) * tilt(90)}}, 0.3) then return end
			end
			anim(A, "idle")
			if not wait_(my, math.clamp(flen, 1, 3)) then return end
			if not executeOn() then return end
			die(V)
			anim(A, "idle")
			if wait_(my, 3) then cleanup(killed) end
			return
		end

		if finisher == 17 then
			-- 空中抓住，砸向地面
			local high = O + up * 30
			local ap, vp = high - F * 1.5, high + F * 1.5
			A.cf, V.cf = stand(A, -3, F), stand(V, 1, -F)
			if not wait_(my, 0.8) then return end
			anim(A, "fly1")
			if not move(my, {{A, CFrame.lookAt(ap, ap + F)}, {V, CFrame.lookAt(vp, vp - F)}}, 0.6) then return end
			anim(A, "grab")
			if not wait_(my, 0.8) then return end
			anim(A, "slam")
			V.grounded = true
			local land = O + F * 3 + up * V.h
			if not move(my, {{V, CFrame.lookAt(land, land - F)}}, 0.25) then return end
			impact(O + F * 3 + up, true)
			local flen, fall = anim(V, "hfall")
			if fall then
				task.delay(math.max(flen - 0.1, 0.1), function()
					if alive(my) then fall:AdjustSpeed(0) end
				end)
			else
				flen = 0.5
				local p = O + F * 3 + up * 0.7
				if not move(my, {{V, CFrame.lookAt(p, p - F) * CFrame.Angles(math.rad(90), 0, 0)}}, 0.3) then return end
			end
			anim(A, "idle")
			local down = O - F * 2 + up * A.h
			if not move(my, {{A, CFrame.lookAt(down, down + F)}}, 0.5) then return end
			if not wait_(my, math.clamp(flen - 0.5, 0.3, 2.5)) then return end

			if not executeOn() then return end
			die(V)
			anim(A, "idle")
			if wait_(my, 3) then cleanup(killed) end
			return
		end

		if finisher == 16 then
			local function face(a, p, q)
				p = Vector3.new(p.X, O.Y + a.h, p.Z)
				local d = Vector3.new(q.X - p.X, 0, q.Z - p.Z)
				return CFrame.lookAt(p, p + (d.Magnitude > 0.1 and d.Unit or F))
			end
			-- 绕着对手换位后贴近
			local function close(x, y, turn, dist)
				local d = (x.cf.Position - y.cf.Position) * Vector3.new(1, 0, 1)
				d = d.Magnitude > 0.1 and d.Unit or -F
				d = CFrame.Angles(0, math.rad(turn), 0):VectorToWorldSpace(d)
				local yp = y.cf.Position
				local xp = yp + d * (dist or 2.5)
				anim(x, "walk")
				return move(my, {{x, face(x, xp, yp)}, {y, face(y, yp, xp)}}, 0.18)
			end
			-- 一招：kind = hit 打中 / block 格挡 / dodge 闪开
			local function strike(x, y, name, kind, side)
				local len = anim(x, name) or 0.6
				if not wait_(my, name == "kick" and math.min(len * KICK_HIT, 0.5) or 0.16) then return false end
				local base = y.cf
				local react
				if kind == "dodge" then
					react = base * CFrame.new(3 * side, 0, 1) * CFrame.Angles(0, 0, math.rad(-22 * side))
				else
					local push = kind == "block" and 0.7 or 1.6
					local lean = kind == "block" and 8 or 28
					react = base * CFrame.new(0, 0, push) * CFrame.Angles(math.rad(lean), math.rad(20 * side), 0)
					impact(y.model.Head.Position)
				end
				if not move(my, {{y, react}}, 0.08) then return false end
				return move(my, {{y, face(y, react.Position, x.cf.Position)}}, 0.1)
			end

			A.cf, V.cf = face(A, spot(A, -6), O), face(V, spot(V, 6), O)
			if not wait_(my, 1) then return end
			anim(A, "walk") anim(V, "walk")
			if not move(my, {{A, stand(A, -1.3, F)}, {V, stand(V, 1.3, -F)}}, 0.5) then return end

			-- 每项：谁出手(1=进攻方)、招式、结果、换位角度
			local script = {
				{1,"punch","block",0}, {2,"punch","dodge",0}, {1,"punch","hit",30}, {1,"kick","block",0},
				{2,"punch","hit",-40}, {2,"punch","hit",0}, {2,"kick","dodge",0}, {1,"upper","hit",45},
				{2,"kick","hit",-60}, {1,"punch","dodge",0}, {1,"punch","hit",90}, {2,"upper","block",0},
				{1,"kick","hit",-90}, {2,"punch","hit",60}, {1,"punch","hit",0}, {2,"punch","block",0},
			}
			for i, step in ipairs(script) do
				local x, y = A, V
				if step[1] == 2 then x, y = V, A end
				if not close(x, y, step[4]) then return end
				if not strike(x, y, step[2], step[3], i % 2 == 0 and 1 or -1) then return end
			end

			-- 对拼连拳
			if not close(A, V, 0, 2.4) then return end
			anim(A, "combo") anim(V, "combo")
			for i = 1, 12 do
				if not wait_(my, 0.12) then return end
				impact((A.model.Head.Position + V.model.Head.Position) / 2, i == 12)
				local who = i % 2 == 0 and A or V
				local base = who.cf
				if not move(my, {{who, base * CFrame.new(0, 0, 0.5) * CFrame.Angles(math.rad(14), 0, 0)}}, 0.05) then return end
				if not move(my, {{who, base}}, 0.05) then return end
			end

			-- 双方弹开，最后一次对冲
			stopAnims(A) stopAnims(V)
			local c = (A.cf.Position + V.cf.Position) / 2
			local d = (V.cf.Position - A.cf.Position) * Vector3.new(1, 0, 1)
			d = d.Magnitude > 0.1 and d.Unit or F
			local ap, vp = c - d * 9, c + d * 9
			if not move(my, {{A, face(A, ap, vp)}, {V, face(V, vp, ap)}}, 0.25) then return end
			if not wait_(my, 1) then return end
			anim(A, "walk") anim(V, "walk")
			ap, vp = c - d * 1.3, c + d * 1.3
			if not move(my, {{A, face(A, ap, vp)}, {V, face(V, vp, ap)}}, 0.2) then return end
			if not strike(V, A, "punch", "dodge", 1) then return end
			if not close(A, V, 0) then return end
			local len = anim(A, "upper") or 0.6
			if not wait_(my, math.min(len * 0.4, 0.5)) then return end
			impact(V.model.Head.Position, true)
			local away = A.cf.LookVector
			local vpos = V.cf.Position
			local high = vpos + away * 5 + up * 6
			if not move(my, {{V, CFrame.lookAt(high, high - away) * CFrame.Angles(math.rad(45), 0, 0)}}, 0.25) then return end
			V.grounded = true
			local ground = Vector3.new(vpos.X, O.Y + 0.7, vpos.Z) + away * 11
			if not move(my, {{V, CFrame.lookAt(ground, ground - away) * CFrame.Angles(math.rad(90), 0, 0)}}, 0.3) then return end
			impact(ground, true)
			anim(A, "idle")
			if not wait_(my, 1.5) then return end
			die(V)
			if wait_(my, 3) then cleanup(killed) end
			return
		end

		if finisher == 15 then
			A.cf, V.cf = stand(A, 1 - KJ_DIST, F), stand(V, 1, -F)
			-- 两边同时立刻播放（不等加载判断，加载完会自动播出来）
			stopAnims(A)
			stopAnims(V)
			local dance, fall = A.tracks.kjdance, V.tracks.kjfall
			if dance then
				dance.Looped = false
				dance:Play(0)
			end
			if fall then
				fall.Looped = false
				fall:Play(0, 1, KJ_FALL_SPEED)
			end

			local t = 0
			while dance and dance.Length <= 0 and t < 1.5 do
				t += RunService.Heartbeat:Wait()
				if not alive(my) then return end
			end
			-- 直接加载不出来：按商城表情来播
			if not dance or dance.Length <= 0 then
				local ok, success, track = pcall(function()
					return A.hum:PlayEmoteAndGetAnimTrackById(ID.kjdance)
				end)
				if not alive(my) then return end
				if ok and success and track then
					dance, t = track, 0
					A.tracks.kjemote = track -- 结束时一起停掉
					print("已用表情方式播放舞蹈")
					while dance.Length <= 0 and t < 1.5 do
						t += RunService.Heartbeat:Wait()
						if not alive(my) then return end
					end
					t = dance.TimePosition
				else
					warn("舞蹈两种方式都播放失败：", ID.kjdance, ok, success, track)
				end
			end

			local len = dance and dance.Length > 0 and dance.Length or 4
			-- 后台盯着散架动画，快播完就定住
			task.spawn(function()
				while fall and alive(my) and fall.IsPlaying do
					if fall.Length > 0 and fall.TimePosition >= fall.Length - 0.1 then
						fall:AdjustSpeed(0)
						break
					end
					RunService.Heartbeat:Wait()
				end
			end)
			-- 等舞蹈完整播完再击飞
			local waited = 0
			while true do
				waited += RunService.Heartbeat:Wait()
				if not alive(my) then return end
				if dance and dance.Length > 0 then
					if dance.TimePosition >= dance.Length - 0.05 or (not dance.IsPlaying and waited > 0.3)
						or waited > len + 2 then break end
				elseif waited >= len then
					break
				end
			end

			impact(V.model.Head.Position, true)
			camFollow = true
			local from, e = V.cf, 0
			repeat
				e += RunService.Heartbeat:Wait()
				if not alive(my) then return end
				local k = math.min(e / 1.1, 1)
				local o = 1 - (1 - k) * (1 - k)
				V.cf = (from + F * KJ_PUSH * o + up * math.sin(k * math.pi) * 25)
					* CFrame.Angles(math.rad(360 * 3 * o), 0, 0)
			until k >= 1
			V.grounded = true
			V.cf = (from + F * KJ_PUSH) * CFrame.Angles(math.rad(90), 0, 0)
			impact(V.cf.Position, true)
			if not wait_(my, 0.8) then return end
			die(V)
			if wait_(my, 3) then cleanup(killed) end
			return
		end

		A.cf, V.cf = stand(A, -7, F), stand(V, 1, -F)
		if not wait_(my, 1) then return end
		if not walk(my, A, stand(A, -1.8, F), 1.4) then return end

		if finisher == 1 then
			for i = 1, 6 do
				if not punchHit("punch", 0.18) then return end
			end
			stopAnims(A)
			if not move(my, {{A, stand(A, -3, F)}}, 0.3) then return end
			if not wait_(my, 0.9) then return end -- 蓄力
			anim(A, "upper")
			if not move(my, {{A, stand(A, -1, F)}}, 0.2) then return end
			shatter(F * 45)
		elseif finisher == 2 then
			anim(A, "grab")
			local center = spot(A, -1.8)
			local angle, speed, e = 0, 3, 0
			local function swingAt()
				local dir = CFrame.Angles(0, angle, 0):VectorToWorldSpace(F)
				A.cf = CFrame.lookAt(center, center + dir)
				local p = center + dir * 4 + up * 0.5
				V.cf = CFrame.lookAt(p, p + up, dir) -- 头朝外横着
			end
			repeat
				local dt = RunService.Heartbeat:Wait()
				if not alive(my) then return end
				e += dt
				speed = math.min(speed + dt * 6, 18)
				angle += speed * dt
				swingAt()
			until e >= 3.2 and angle % (math.pi * 2) < 0.4
			anim(A, "slam")
			local from = V.cf
			if not move(my, {{V, from + F * 14 + up * 5}}, 0.2) then return end
			if not move(my, {{V, from + F * 26 - up * (from.Position.Y - O.Y - 1)}}, 0.18) then return end
			shatter(F * 30)
		elseif finisher == 3 then
			if not punchHit("kick", 0.4) then return end
			V.grounded = true
			local landing = spot(V, 4)
			if not move(my, {{V, CFrame.lookAt(landing, landing - F) * CFrame.Angles(math.rad(90), 0, 0)}}, 0.3) then return end
			if not wait_(my, 1) then return end
			local top = O + F * 4 + up * 30
			anim(A, "upper")
			if not move(my, {{A, CFrame.lookAt(top, top + F)}}, 0.5) then return end
			if not wait_(my, 0.5) then return end
			anim(A, "slam")
			local down = O + F * 4 + up * (A.h - 0.6)
			if not move(my, {{A, CFrame.lookAt(down, down + F) * CFrame.Angles(math.rad(-20), 0, 0)}}, 0.14) then return end
			shatter(Vector3.zero)
			impact(O + F * 4 + up, true)
		elseif finisher == 4 then
			-- 锁喉提起
			anim(A, "grab")
			local lifted = stand(V, 0.2, -F) + up * 1.4
			if not move(my, {{V, lifted * CFrame.Angles(math.rad(-8), 0, 0)}}, 0.4) then return end
			for i = 1, 14 do
				if not move(my, {{V, lifted * CFrame.Angles(0, 0, math.rad(i % 2 == 0 and 9 or -9))}}, 0.12) then return end
			end
			if not move(my, {{V, stand(V, 0.8, -F)}}, 0.2) then return end
			if not move(my, {{A, stand(A, -KICK_DIST, F)}}, 0.3) then return end
			local len = anim(A, "kick") or 1
			if not wait_(my, len * KICK_HIT) then return end
			local head = V.model.Head
			impact(head.Position, true)
			if deathEnabled and V.dummy then
				if V.joints.Neck then V.joints.Neck:Destroy() end
				head.Anchored, head.CanCollide = false, true
				head.AssemblyLinearVelocity = F * 55 + up * 35
				head.AssemblyAngularVelocity = Vector3.new(20, 5, 10)
			elseif deathEnabled then
				anim(V, "headless")
			end
			if not wait_(my, 0.6) then return end
			V.grounded = true
			local p = spot(V, 3)
			if not move(my, {{V, CFrame.lookAt(p, p - F) * CFrame.Angles(math.rad(90), 0, 0)}}, 0.35) then return end
			if not wait_(my, 1) then return end
			die(V)
		elseif finisher == 5 then
			-- 打倒后骑上去疯狂打脸
			if not punchHit("punch", 0.2) then return end
			V.grounded = true
			local p = O + F * 1.5 + up * 0.7
			if not move(my, {{V, CFrame.lookAt(p, p - F) * CFrame.Angles(math.rad(90), 0, 0)}}, 0.25) then return end
			impact(p)
			if not wait_(my, 0.4) then return end
			V.lockLift = V.lift
			local head = V.model.Head.Position
			local at = Vector3.new(head.X, O.Y + KILL_UP, head.Z) - F * KILL_BACK
			if not move(my, {{A, CFrame.lookAt(at, at + F) * CFrame.Angles(math.rad(-55), 0, 0)}}, 0.3) then return end
			local _, combo = anim(A, "combo")
			if combo then
				combo.Looped = true
				combo:AdjustSpeed(1.8)
			end
			for i = 1, 30 do
				if not wait_(my, 0.12) then return end
				impact(head, i == 30)
			end
			if combo then combo.Looped = false end
			die(V)
		elseif finisher == 7 then
			-- 抓着腿左右来回抡摔
			anim(A, "grab")
			local c = O + F * -1.8
			local side = F:Cross(up)
			for i = 1, 7 do
				local sg = i % 2 == 0 and -1 or 1
				local d = side * sg
				local ap = c + up * A.h
				local mid = c + up * (A.h + 6)
				if not move(my, {{V, CFrame.lookAt(mid, mid + d)}, {A, CFrame.lookAt(ap, ap + F)}}, 0.18) then return end
				local p = c + d * 4.5 + up * 0.7
				anim(A, "slam")
				if not move(my, {{V, CFrame.lookAt(p, p + d) * CFrame.Angles(math.rad(-90), 0, 0)},
					{A, CFrame.lookAt(ap, ap + d)}}, 0.14) then return end
				impact(p + d * 2, i == 7)
				if not wait_(my, 0.18) then return end
			end
			shatter(Vector3.zero)
		elseif finisher == 8 then
			-- 旋转连环踢
			local x = -1.8
			for i = 1, 6 do
				anim(A, "kick")
				local base = stand(A, x, F)
				for n = 1, 4 do
					if not move(my, {{A, base * CFrame.Angles(0, math.rad(n * 90), 0)}}, 0.05) then return end
				end
				local head = V.model.Head.Position
				impact(head)
				x += 1
				if not move(my, {{V, stand(V, x + 2.8, -F) * CFrame.Angles(math.rad(22), 0, 0)}}, 0.08) then return end
				if not move(my, {{V, stand(V, x + 2.8, -F)}, {A, stand(A, x, F)}}, 0.14) then return end
			end
			local len = anim(A, "kick") or 1
			if not wait_(my, len * KICK_HIT) then return end
			local far = spot(V, x + 22) + up * 4
			if not move(my, {{V, CFrame.lookAt(far, far - F) * CFrame.Angles(math.rad(80), 0, 0)}}, 0.25) then return end
			shatter(F * 30)
		elseif finisher == 9 then
			-- 瞬影来回冲刺
			local center = spot(V, 1)
			for i = 1, 10 do
				local d = CFrame.Angles(0, math.rad(i * 162), 0):VectorToWorldSpace(F)
				local p = center + d * 9
				p = Vector3.new(p.X, O.Y + A.h, p.Z)
				anim(A, i % 2 == 0 and "punch" or "slam")
				if not move(my, {{A, CFrame.lookAt(p, p + d) * CFrame.Angles(math.rad(-30), 0, 0)}}, 0.1) then return end
				local head = V.model.Head.Position
				impact(head)
				V.cf = stand(V, 1, -F) * CFrame.Angles(math.rad(math.random(-20, 20)), math.rad(math.random(-60, 60)), 0)
					+ up * math.min(i * 0.25, 2)
			end
			local back = stand(A, -7, -F) -- 背对对手收招
			if not move(my, {{A, back}}, 0.15) then return end
			anim(A, "idle")
			if not wait_(my, 1.2) then return end
			shatter(Vector3.zero)
		elseif finisher == 10 then
			-- 挑飞后空中接连追击
			if not punchHit("upper", 0.25) then return end
			local h = 10
			for i = 1, 5 do
				local vp = spot(V, 1) + up * h
				if not move(my, {{V, CFrame.lookAt(vp, vp - F) * CFrame.Angles(math.rad(i * 70), 0, 0)}}, 0.18) then return end
				local ap = vp - F * (i % 2 == 0 and -2.3 or 2.3)
				anim(A, i % 2 == 0 and "punch" or "kick")
				if not move(my, {{A, CFrame.lookAt(ap, Vector3.new(vp.X, ap.Y, vp.Z))}}, 0.12) then return end
				if not wait_(my, 0.12) then return end
				impact(V.model.Head.Position)
				h += 4
			end
			local top = spot(V, 1) + up * (h + 4)
			if not move(my, {{A, CFrame.lookAt(top, top + F)}}, 0.15) then return end
			anim(A, "slam")
			if not wait_(my, 0.2) then return end
			V.grounded = true
			local g = O + F * 1 + up * 0.7
			if not move(my, {{V, CFrame.lookAt(g, g - F) * CFrame.Angles(math.rad(90), 0, 0)}}, 0.14) then return end
			shatter(Vector3.zero)
			impact(g, true)
			if not move(my, {{A, stand(A, -3, F)}}, 0.35) then return end
		elseif finisher == 11 then
			-- 两人螺旋升空，再头朝下砸落
			anim(A, "grab")
			local c = spot(V, -0.2)
			local e = 0
			repeat
				e += RunService.Heartbeat:Wait()
				if not alive(my) then return end
				local k = math.min(e / 3, 1)
				local turn = CFrame.Angles(0, k * k * math.pi * 14, 0)
				local d = turn:VectorToWorldSpace(F)
				local mid = c + up * (k * 30)
				A.cf = CFrame.lookAt(mid - d * 1.8, mid + d * 1.8)
				V.cf = CFrame.lookAt(mid + d * 1.8, mid - d * 1.8)
			until e >= 3
			anim(A, "slam")
			V.grounded = true
			local g = Vector3.new(c.X, O.Y + 1, c.Z) + F * 3
			if not move(my, {{V, CFrame.lookAt(g, g - F) * CFrame.Angles(math.rad(180), 0, 0)}}, 0.25) then return end
			impact(g, true)
			shatter(Vector3.zero)
			if not move(my, {{A, stand(A, -4, F)}}, 0.4) then return end
		elseif finisher == 12 then
			-- 抓住脚在地上拖一段，再抡起甩出
			if not punchHit("kick", 0.4) then return end
			V.grounded = true
			local function lying(x)
				local p = O + F * x + up * 0.7
				return CFrame.lookAt(p, p - F) * CFrame.Angles(math.rad(90), 0, 0)
			end
			if not move(my, {{V, lying(1)}}, 0.25) then return end
			if not wait_(my, 0.5) then return end
			anim(A, "grab")
			if not move(my, {{A, stand(A, -2.2, F)}}, 0.3) then return end
			anim(A, "walk")
			local e = 0
			repeat
				e += RunService.Heartbeat:Wait()
				if not alive(my) then return end
				local k = math.min(e / 2.5, 1)
				A.cf = stand(A, -2.2 - 14 * k, F)
				V.cf = lying(1 - 14 * k)
				if math.random() < 0.3 then impact(V.cf.Position) end
			until e >= 2.5
			anim(A, "slam")
			V.grounded = false
			local high = O + F * -15 + up * 12
			if not move(my, {{V, CFrame.lookAt(high, high - F)}}, 0.2) then return end
			V.grounded = true
			if not move(my, {{V, lying(6)}}, 0.3) then return end
			impact(V.cf.Position, true)
			shatter(F * 20)
		elseif finisher == 13 then
			-- 召唤落雷
			anim(A, "upper")
			if not move(my, {{A, stand(A, -7, F)}}, 0.3) then return end
			local function bolt(target)
				local last = target + up * 60
				for i = 1, 8 do
					local nextPos = target + up * (60 - i * 7.5)
						+ (i < 8 and Vector3.new(math.random(-3, 3), 0, math.random(-3, 3)) or Vector3.zero)
					local p = Instance.new("Part")
					p.Anchored, p.CanCollide, p.CanQuery = true, false, false
					p.Material, p.Color = Enum.Material.Neon, Color3.fromRGB(150, 200, 255)
					p.Size = Vector3.new(0.6, 0.6, (nextPos - last).Magnitude)
					p.CFrame = CFrame.lookAt((last + nextPos) / 2, nextPos, F)
					p.Parent = folder
					Debris:AddItem(p, 0.15)
					last = nextPos
				end
				impact(target, true)
			end
			for i = 1, 6 do
				bolt(V.model.Head.Position)
				local tilt = CFrame.Angles(0, 0, math.rad(i % 2 == 0 and 14 or -14))
				if not move(my, {{V, stand(V, 1, -F) * tilt}}, 0.08) then return end
				if not wait_(my, 0.3) then return end
			end
			shatter(Vector3.zero)
		elseif finisher == 14 then
			-- 蓄力气功，一掌轰飞
			if not move(my, {{A, stand(A, -9, F)}}, 0.4) then return end
			anim(A, "grab")
			local orb = Instance.new("Part")
			orb.Shape, orb.Material, orb.Color = Enum.PartType.Ball, Enum.Material.Neon, Color3.fromRGB(80, 180, 255)
			orb.Anchored, orb.CanCollide, orb.CanQuery = true, false, false
			orb.Size = Vector3.one * 0.3
			orb.Position = A.cf.Position + F * 2.5 + up * 0.5
			orb.Parent = folder
			local e = 0
			repeat
				e += RunService.Heartbeat:Wait()
				if not alive(my) then return end
				orb.Size = Vector3.one * (0.3 + math.min(e / 2, 1) * 4)
			until e >= 2
			local from, to = orb.Position, V.cf.Position
			anim(A, "punch")
			e = 0
			repeat
				e += RunService.Heartbeat:Wait()
				if not alive(my) then return end
				orb.Position = from:Lerp(to, math.min(e / 0.25, 1))
			until e >= 0.25
			orb:Destroy()
			impact(to, true)
			local far = spot(V, 20) + up * 3
			if not move(my, {{V, CFrame.lookAt(far, far - F) * CFrame.Angles(math.rad(75), 0, 0)}}, 0.3) then return end
			V.grounded = true
			shatter(F * 40)
		else
			-- 终极连招：绕着对手高速连打
			local moves = {"punch", "kick", "upper"}
			local center = spot(V, 1)
			for i = 1, 16 do
				local dir = CFrame.Angles(0, math.rad(i * 135), 0):VectorToWorldSpace(F)
				local p = center + dir * 2.3
				p = Vector3.new(p.X, O.Y + A.h, p.Z)
				if not move(my, {{A, CFrame.lookAt(p, Vector3.new(center.X, p.Y, center.Z))}}, 0.05) then return end
				anim(A, moves[i % 3 + 1])
				if not wait_(my, 0.09) then return end
				local head = V.model.Head.Position
				impact(head)
				local base = stand(V, 1, -F)
				V.cf = base * CFrame.Angles(math.rad(math.random(-25, 30)), math.rad(math.random(-30, 30)), 0)
			end
			if not move(my, {{A, stand(A, -1.2, F)}, {V, stand(V, 1, -F)}}, 0.15) then return end
			anim(A, "upper")
			if not wait_(my, 0.25) then return end
			local high = spot(V, 3) + up * 22
			if not move(my, {{V, CFrame.lookAt(high, high - F) * CFrame.Angles(math.rad(70), 0, 0)}}, 0.3) then return end
			local above = O + F * 2 + up * 28
			if not move(my, {{A, CFrame.lookAt(above, above + F)}}, 0.25) then return end
			anim(A, "slam")
			if not wait_(my, 0.2) then return end
			V.grounded = true
			local ground = spot(V, 5)
			ground = Vector3.new(ground.X, O.Y + 0.7, ground.Z)
			if not move(my, {{V, CFrame.lookAt(ground, ground - F) * CFrame.Angles(math.rad(90), 0, 0)}}, 0.16) then return end
			shatter(Vector3.zero)
			if not move(my, {{A, stand(A, 0, F)}}, 0.4) then return end
		end

		if not wait_(my, 1) then return end
		anim(A, "idle")
		if wait_(my, 3) then cleanup(killed) end
		return
	end

	if gunMode then
		local function stand(a, x) local p = O + F * x + Vector3.new(0, a.h, 0) return CFrame.lookAt(p, p + F) end
		-- 假人背对玩家
		A.cf, V.cf = stand(A, -GUN_DIST / 2), stand(V, GUN_DIST / 2)
		anim(A, "idle")
		local pose = V.tracks.gunpose
		stopAnims(V)
		if pose and pose.Length > 0 then
			pose.Looped = false
			pose:Play(0)
			pose:AdjustSpeed(0) -- 定在第一帧
			pose.TimePosition = 0
		end
		camDir = (S - F * 0.35).Unit
		if not wait_(my, 2) then return end

		local len = math.min(anim(A, "shoot") or 1, 4)
		if not wait_(my, len * GUN_HIT) then return end

		-- 枪口火光、弹道、枪声
		local hand = A.model:FindFirstChild("RightHand")
		local head = V.model.Head.Position
		local from = hand and hand.Position or A.root.Position
		from += F * 1.2
		local function neon(size, cf, life)
			local p = Instance.new("Part")
			p.Anchored, p.CanCollide, p.CanQuery = true, false, false
			p.Material, p.Color = Enum.Material.Neon, Color3.fromRGB(255, 210, 80)
			p.Size, p.CFrame, p.Parent = size, cf, folder
			Debris:AddItem(p, life)
		end
		neon(Vector3.one * 0.9, CFrame.new(from), 0.06)
		neon(Vector3.new(0.12, 0.12, (head - from).Magnitude), CFrame.lookAt((from + head) / 2, head), 0.08)
		impact(head, true)

		-- 假人播放动画，同时震动并向前击飞
		local pushStart = V.cf
		if pose and pose.Length > 0 then
			pose.TimePosition = 0
			pose:AdjustSpeed(1)
			task.delay(math.max(pose.Length - 0.08, 0.1), function()
				if alive(my) then pose:AdjustSpeed(0) end -- 停在最后姿势
			end)
		end
		V.grounded = true

		local aBase = A.cf
		local e = 0
		repeat
			e += RunService.Heartbeat:Wait()
			if not alive(my) then return end
			-- 后坐力：快速后仰再回正
			local r = e < 0.07 and e / 0.07 or math.max(1 - (e - 0.07) / 0.35, 0)
			A.cf = aBase * CFrame.new(0, 0, 1.1 * r) * CFrame.Angles(math.rad(14 * r), 0, 0)
			-- 击飞 + 逐渐减弱的震动
			local k = math.min(e / 0.4, 1)
			local amp = math.max(1 - e / 0.7, 0)
			local jitter = Vector3.new(math.random() - 0.5, 0, math.random() - 0.5) * amp * 0.9
			local lift = Vector3.new(0, math.sin(k * math.pi) * 1.5, 0)
			V.cf = (pushStart + F * GUN_PUSH * (1 - (1 - k) ^ 2) + lift + jitter)
				* CFrame.Angles(0, 0, math.rad((math.random() - 0.5) * 16 * amp))
		until e >= 0.75
		V.cf = pushStart + F * GUN_PUSH
		impact(V.root.Position - Vector3.new(0, 2, 0))

		if not wait_(my, 2) then return end
		die(V)
		anim(A, "idle")
		if wait_(my, 3) then cleanup(killed) end
		return
	end

	if smash then
		local function pos(x, y) return O + F * x + Vector3.new(0, y, 0) end
		local function stand(a, x, dir) local p = pos(x, a.h) return CFrame.lookAt(p, p + dir) end
		A.cf, V.cf = stand(A, -6, F), stand(V, 0.5, -F)
		anim(A, "idle")
		if not wait_(my, 1) then return end

		-- 走向假人
		if not walk(my, A, stand(A, -1.8, F), 1.6) then return end
		local headOff = V.root.CFrame:PointToObjectSpace(V.model.Head.Position)

		-- 按头的位置反推对方身体：pitch 越接近 -90 越趴向地面
		local function holding(x, y, pitch)
			local p = pos(x, 0)
			local rot = CFrame.lookAt(p, p - F).Rotation * CFrame.Angles(math.rad(pitch), 0, 0)
			return rot + (pos(x, y) - rot:VectorToWorldSpace(headOff))
		end
		local x = -1.8 + 2.2
		local upPose = {{A, stand(A, -1.8, F)}, {V, holding(x, A.h + 1.3, -20)}}
		local downPose = {
			{A, (stand(A, -1.8, F) + Vector3.new(0, -1.3, 0)) * CFrame.Angles(math.rad(-50), 0, 0)},
			{V, holding(x, 0.6, -88)},
		}

		-- 抓起头
		local _, grab = anim(A, "grab")
		if grab then grab.Looped = true end
		if not move(my, upPose, 0.5) then return end
		if not wait_(my, 0.5) then return end

		for i = 1, SMASH_COUNT do
			local last = i == SMASH_COUNT
			if last and not wait_(my, 0.5) then return end
			if not move(my, downPose, 0.12) then return end
			impact(pos(x, 0.3), last)
			if not wait_(my, 0.1) then return end
			if not last and not move(my, upPose, 0.22) then return end
		end
		if grab then grab.Looped = false end

		die(V)
		if not move(my, {{A, stand(A, -3, F)}}, 0.6) then return end
		anim(A, "idle")
		if wait_(my, 3) then cleanup(killed) end
		return
	end

	if sword then
		local up = Vector3.yAxis
		local function face(p, q)
			local d = Vector3.new(q.X - p.X, 0, q.Z - p.Z)
			if d.Magnitude < 0.1 then d = F end
			return CFrame.lookAt(p, p + d)
		end
		local function spot(a, p) return Vector3.new(p.X, O.Y + a.h, p.Z) end
		local function flat(v)
			v = v * Vector3.new(1, 0, 1)
			return v.Magnitude > 0.01 and v.Unit or F
		end
		-- x 冲到离 y 指定距离处，两人对视
		local function closeIn(x, y, dist)
			local yp = spot(y, y.cf.Position)
			local xp = spot(x, yp + flat(x.cf.Position - yp) * dist)
			anim(x, "walk")
			local ok = move(my, {{x, face(xp, yp)}, {y, face(yp, xp)}}, 0.35)
			stopAnims(x)
			return ok
		end
		local function tilt(x, y, z) return CFrame.Angles(math.rad(x), math.rad(y), math.rad(z)) end
		-- 闪避：后撤 / 侧闪 / 下蹲 / 绕背
		local function dodge(y, x, kind, side)
			local base = y.cf
			if kind == "back" then
				return move(my, {{y, base * CFrame.new(0, 0, 4) * tilt(22, 0, 0)}}, 0.14)
			elseif kind == "side" then
				return move(my, {{y, base * CFrame.new(4 * side, 0, 0.5) * tilt(0, 0, -25 * side)}}, 0.14)
			elseif kind == "duck" then
				return move(my, {{y, base * CFrame.new(0, -0.8, 0) * tilt(-60, 0, 0)}}, 0.12)
			end
			local xp = x.cf.Position
			local mid = spot(y, xp + x.cf.RightVector * 4 * side)
			local behind = spot(y, xp - x.cf.LookVector * 3.5)
			if not move(my, {{y, face(mid, xp) * tilt(0, 0, -30 * side)}}, 0.14) then return false end
			return move(my, {{y, face(behind, xp)}}, 0.14)
		end
		local function recover(y, x)
			local p = spot(y, y.cf.Position)
			return move(my, {{y, face(p, x.cf.Position)}}, 0.18)
		end
		-- x 出招，y 闪开
		local function attack(x, y, name, kind, side)
			local len = math.min(anim(x, name) or 0.8, 2)
			if not wait_(my, math.max(len * SWORD_HIT - 0.12, 0)) then return false end
			if not dodge(y, x, kind, side or 1) then return false end
			if not wait_(my, len * (1 - SWORD_HIT)) then return false end
			stopAnims(x)
			return recover(y, x)
		end
		-- 打中：y 受击后退
		local function struck(y, push, side)
			local head = y.model:FindFirstChild("Head")
			if head then impact(head.Position) end
			local base = y.cf
			if not move(my, {{y, base * CFrame.new(0, 0, push) * tilt(28, 18 * side, 8 * side)}}, 0.1) then return false end
			return move(my, {{y, base * CFrame.new(0, 0, push)}}, 0.18)
		end

		A.cf, V.cf = face(spot(A, O - F * 6), O), face(spot(V, O + F * 4), O)
		anim(A, "idle")
		if not wait_(my, 1.5) then return end

		-- 1、2：挥砍，假人后撤、侧闪
		if not closeIn(A, V, 4) then return end
		if not attack(A, V, "slash", "back") then return end
		if not closeIn(A, V, 4) then return end
		if not attack(A, V, "slash", "side", 1) then return end
		-- 3：假人突拳，玩家后撤
		if not closeIn(V, A, 3) then return end
		if not attack(V, A, "punch", "back") then return end
		-- 4：重击劈空，假人绕背
		if not closeIn(A, V, 4) then return end
		if not attack(A, V, "heavy", "behind", -1) then return end
		-- 5：假人连拳命中玩家
		if not closeIn(V, A, 2.6) then return end
		anim(V, "combo")
		for i = 1, 3 do
			if not wait_(my, 0.25) then return end
			if not struck(A, 0.8, i % 2 == 0 and 1 or -1) then return end
			local step = V.cf.LookVector * 0.8
			if not move(my, {{V, V.cf + step}}, 0.06) then return end
		end
		stopAnims(V)
		-- 6：连续两刀，下蹲和侧闪
		if not closeIn(A, V, 4) then return end
		if not attack(A, V, "slash", "duck") then return end
		if not attack(A, V, "slash", "side", -1) then return end
		-- 7：假人飞踢落空
		if not closeIn(V, A, 3) then return end
		if not attack(V, A, "kick", "side", 1) then return end
		-- 8：挥砍擦中
		if not closeIn(A, V, 3.5) then return end
		local slen = math.min(anim(A, "slash") or 0.8, 2)
		if not wait_(my, slen * SWORD_HIT) then return end
		if not struck(V, 2, 1) then return end
		if not wait_(my, slen * (1 - SWORD_HIT)) then return end

		-- 终结重击，打倒在地
		if not closeIn(A, V, 3.5) then return end
		local hlen = math.min(anim(A, "heavy") or 1, 2.5)
		if not wait_(my, hlen * SWORD_HIT) then return end
		impact(V.model.Head.Position, false)
		local away = flat(V.cf.Position - A.cf.Position)
		local landAt = spot(V, V.cf.Position + away * 5)
		local mid = spot(V, V.cf.Position + away * 3) + up * 1.5
		if not move(my, {{V, face(mid, A.cf.Position) * tilt(40, 0, 0)}}, 0.2) then return end
		if not move(my, {{V, face(landAt, A.cf.Position)}}, 0.18) then return end
		V.grounded = true
		local flen, fall = anim(V, "fall")
		if fall then
			task.delay(math.max(flen - 0.1, 0.1), function()
				if alive(my) then fall:AdjustSpeed(0) end
			end)
		else
			if not move(my, {{V, face(landAt, A.cf.Position) * tilt(90, 0, 0)}}, 0.2) then return end
		end
		impact(V.root.Position)
		if not wait_(my, 1.5) then return end
		stopAnims(A)

		-- 走近，循环击杀动画 6 秒
		local head = V.model.Head.Position
		local back = flat(A.cf.Position - head)
		local side = back:Cross(up)
		local stand = spot(A, head + side * SWORD_DIST)
		if not walk(my, A, face(stand, head), 1.5) then return end
		V.lockLift = V.lift
		camDir = flat(side + back)
		local _, ex = anim(A, "execute")
		if ex then ex.Looped = true end
		for i = 1, 10 do
			if not wait_(my, 0.6) then return end
			impact(V.model.Head.Position, i == 10)
		end
		if ex then ex.Looped = false end
		die(V)
		anim(A, "idle")
		if wait_(my, 3) then cleanup(killed) end
		return
	end

	if hero then
		-- 低空版：招式里的上下移动按比例缩小
		local up = Vector3.yAxis * (heroLow and LOW_SCALE or 1)
		local function alt(y)
			if heroLow and y > 6 then return 6 + (y - 6) * LOW_SCALE end
			return math.max(y, 0)
		end
		local function air(x, y, z) return O + F * x + Vector3.yAxis * alt(y) + S * (z or 0) end
		local function face(p, q) local d = Vector3.new(q.X - p.X, 0, q.Z - p.Z)
			if d.Magnitude < 0.1 then d = F end
			return CFrame.lookAt(p, p + d) end
		local function look(p, d)
			d = d.Magnitude > 0.01 and d.Unit or F
			return CFrame.lookAt(p, p + d, math.abs(d.Y) > 0.98 and F or up)
		end

		-- 沿弧线飞，身体跟着飞行方向转；list = {{角色, 终点, 弯曲}}
		local function fly(list, dur)
			local data, longest = {}, 0
			for i, m in ipairs(list) do
				local p0, p2 = m[1].cf.Position, m[2]
				data[i] = {p0, (p0 + p2) / 2 + (m[3] or Vector3.zero) * 2, p2}
				longest = math.max(longest, (p2 - p0).Magnitude + (m[3] or Vector3.zero).Magnitude)
			end
			dur = dur or math.clamp(longest / FLY_SPEED, 0.18, 1.2)
			local e = 0
			repeat
				local dt = RunService.Heartbeat:Wait()
				e += dt
				if not alive(my) then return false end
				local k = math.min(e / dur, 1)
				local t = k * 0.6 + k * k * (3 - 2 * k) * 0.4
				for i, m in ipairs(list) do
					local p0, p1, p2 = table.unpack(data[i])
					local pos = p0:Lerp(p1, t):Lerp(p1:Lerp(p2, t), t)
					local tan = (p1 - p0):Lerp(p2 - p1, t)
					local goal = look(pos, tan) * CFrame.Angles(math.rad(FLY_TILT), 0, 0)
					m[1].cf = CFrame.new(pos) * m[1].cf.Rotation:Lerp(goal.Rotation, math.min(dt * 18, 1))
				end
			until k >= 1
			return true
		end

		-- 刹停并面向对手
		local function brake(t)
			local pa, pv = A.cf.Position, V.cf.Position
			return move(my, {{A, face(pa, pv)}, {V, face(pv, pa)}}, t or 0.1)
		end

		local function ring(pos, size)
			local r = Instance.new("Part")
			r.Shape, r.Material = Enum.PartType.Ball, Enum.Material.ForceField
			r.Anchored, r.CanCollide, r.CanQuery = true, false, false
			r.Size, r.Position, r.Parent = Vector3.one, pos, folder
			game:GetService("TweenService"):Create(r, TweenInfo.new(0.35),
				{Size = Vector3.one * size, Transparency = 1}):Play()
			Debris:AddItem(r, 0.4)
		end
		local function boom(a, size)
			local pos = a.model.Head.Position
			impact(pos)
			ring(pos, size or 7)
		end

		-- 受击反应：head 后仰 / body 弯腰 / block 格挡
		local tilts = {head = {35, 20, 0.8}, body = {-40, -10, 1}, block = {10, 0, 0.5}}
		local function react(y, kind, side)
			local r, base = tilts[kind], y.cf
			boom(y)
			local hitCf = base * CFrame.new(0, 0, r[3]) * CFrame.Angles(math.rad(r[1]), math.rad(r[2] * side), math.rad(12 * side))
			if not move(my, {{y, hitCf}}, 0.07) then return false end
			return move(my, {{y, base}}, 0.11)
		end

		-- 被打飞：边退边翻转
		local function knock(y, offset, spins, dur)
			local from, e = y.cf, 0
			repeat
				e += RunService.Heartbeat:Wait()
				if not alive(my) then return false end
				local k = math.min(e / dur, 1)
				local o = 1 - (1 - k) * (1 - k)
				y.cf = (from + offset * o) * CFrame.Angles(math.rad(360 * spins * o), 0, 0)
			until k >= 1
			return true
		end

		-- 飞到对手身边（from 是相对对手的方位）
		local function dash(x, y, from, bend)
			return fly({{x, y.cf.Position + from, bend}})
		end

		-- 开场
		A.cf, V.cf = face(air(-6, A.h), air(6, A.h)), face(air(6, V.h), air(-6, V.h))
		anim(A, "idle") anim(V, "idle")
		if not wait_(my, 2.5) then return end
		ring(air(-6, 1), 12) ring(air(6, 1), 12)
		anim(A, "fly1") anim(V, "fly2")
		if not fly({{A, air(-20, 32), -F * 6}, {V, air(20, 32), F * 6}}, 0.6) then return end
		if not brake(0.2) then return end
		anim(A, "idle") anim(V, "idle")
		if not wait_(my, 0.6) then return end

		-- 回合1：正面对撞两次
		for i = 1, 2 do
			anim(A, "fly1") anim(V, "fly1")
			if not fly({{A, air(-1.7, 32)}, {V, air(1.7, 32)}}) then return end
			anim(A, "punch") anim(V, "punch")
			boom(A, 14) boom(V, 14)
			if not wait_(my, 0.15) then return end
			if not fly({{A, air(-16, 36 - i * 4, 10 * i), S * 8}, {V, air(16, 28 + i * 4, -10 * i), -S * 8}}) then return end
		end

		-- 回合2：玩家绕后踢，假人翻滚飞出
		anim(A, "fly2") anim(V, "idle")
		if not dash(A, V, V.cf.LookVector * -2, S * 16 + up * 6) then return end
		if not brake() then return end
		anim(A, "kick")
		if not wait_(my, 0.25) then return end
		boom(V, 12)
		if not knock(V, A.cf.LookVector * 22, 2, 0.6) then return end

		-- 回合3：假人升到高处俯冲下劈，玩家坠落
		anim(V, "fly2") anim(A, "idle")
		if not fly({{V, A.cf.Position + up * 20, up * 8}}) then return end
		anim(V, "fly1")
		if not dash(V, A, up * 3) then return end
		anim(V, "slam")
		if not wait_(my, 0.15) then return end
		boom(A, 14)
		if not knock(A, up * -16, 1, 0.45) then return end

		-- 回合4：玩家从下方绕上来上勾拳
		anim(A, "fly2") anim(V, "idle")
		if not dash(A, V, up * -3 - F * 1.5, -F * 14) then return end
		if not brake() then return end
		anim(A, "hupper")
		if not wait_(my, 0.3) then return end
		boom(V, 14)
		if not knock(V, up * 18, 1, 0.45) then return end

		-- 回合5：假人猛冲连打，玩家格挡后退
		anim(V, "fly1") anim(A, "idle")
		if not dash(V, A, F * 2.5) then return end
		if not brake() then return end
		anim(V, "combo")
		for i = 1, 5 do
			if not wait_(my, 0.14) then return end
			if not react(A, "block", i % 2 == 0 and 1 or -1) then return end
			local step = V.cf.LookVector * 1.5
			if not move(my, {{A, A.cf + step}, {V, V.cf + step}}, 0.06) then return end
		end

		-- 回合6：两人螺旋缠斗上升
		anim(A, "fly1") anim(V, "fly2")
		local c = (A.cf.Position + V.cf.Position) / 2
		for i = 0, 7 do
			local ang, r = i * math.pi / 2, i % 2 == 0 and 11 or 2
			local off = (F * math.cos(ang) + S * math.sin(ang)) * r
			local h = up * (i * 1.6)
			if not fly({{A, c - off + h}, {V, c + off + h}}, 0.2) then return end
			if r == 2 then boom(i % 4 == 1 and V or A, 9) end
		end

		-- 回合7：假人抓住玩家拖行，甩出去
		anim(V, "fly2") anim(A, "idle")
		if not dash(V, A, F * 2) then return end
		anim(V, "grab")
		for _, goal in ipairs({air(-18, 40, 14), air(14, 34, 18)}) do
			local d = (goal - V.cf.Position).Unit
			if not fly({{V, goal, up * 5}, {A, goal + d * 2.5, up * 5}}, 0.45) then return end
			ring(A.cf.Position, 8)
		end
		anim(V, "slam")
		if not knock(A, -F * 14 - S * 8, 2, 0.55) then return end

		-- 回合8：玩家折线高速连击
		anim(V, "idle")
		for i, from in ipairs({S * 2.2, -S * 2.2, F * 2.2, up * 3, -F * 2.2}) do
			anim(A, "fly1")
			if not dash(A, V, from, (i % 2 == 0 and up or -up) * 5) then return end
			if not brake(0.05) then return end
			anim(A, i % 2 == 0 and "kick" or "punch")
			if not wait_(my, 0.12) then return end
			if not react(V, i % 2 == 0 and "body" or "head", i % 2 == 0 and 1 or -1) then return end
			if not fly({{A, V.cf.Position + from * 4}}, 0.14) then return end
		end

		-- 终结：上勾拳打飞，追上抓住
		anim(A, "fly2")
		if not dash(A, V, -F * 2 - up * 2, -up * 8) then return end
		if not brake() then return end
		anim(A, "hupper")
		if not wait_(my, 0.35) then return end
		boom(V, 18)
		if not knock(V, up * 16 + F * 4, 1, 0.45) then return end
		anim(A, "fly1")
		if not dash(A, V, -F * 2) then return end
		if not brake() then return end
		anim(A, "grab")
		if not wait_(my, 1) then return end

		-- 带着假人俯冲砸地
		anim(A, "fly2")
		local land = air(6, V.h)
		if not fly({{A, air(2.5, A.h + 2), up * 10}, {V, land, up * 10}}, 0.45) then return end
		anim(A, "slam")
		V.grounded = true
		ring(air(6, 1), 30)
		impact(air(6, 0.5), true)

		-- 滚一圈，时长等于倒下动画
		local flen, fall = anim(V, "hfall")
		local dur = math.clamp(flen or 1, 0.6, 2.5)
		if fall then
			task.delay(math.max(dur - 0.08, 0.1), function()
				if alive(my) then fall:AdjustSpeed(0) end
			end)
		end
		anim(A, "idle")
		task.spawn(function()
			move(my, {{A, face(air(-1, A.h), air(10, A.h))}}, 0.4)
		end)
		local from, e = face(land, air(0, V.h)), 0
		repeat
			e += RunService.Heartbeat:Wait()
			if not alive(my) then return end
			local k = math.min(e / dur, 1)
			V.cf = (from + F * 8 * k) * CFrame.Angles(math.rad(90 + (flen and 270 or 360) * k), 0, 0)
		until k >= 1
		if not wait_(my, 0.5) then return end

		-- 扑过去打脸：高度锁定，玩家全程不动位置，只播拳击
		V.lockLift = V.lift
		local h = V.model.Head.Position
		local back = (A.cf.Position - h) * Vector3.new(1, 0, 1)
		back = back.Magnitude > 0.1 and back.Unit or -F
		local spot = Vector3.new(h.X, O.Y + KILL_UP, h.Z) + back * KILL_BACK
		anim(A, "fly1")
		if not fly({{A, spot, up * 5}}, 0.4) then return end
		if not move(my, {{A, face(spot, h) * CFrame.Angles(math.rad(-55), 0, 0)}}, 0.15) then return end
		camDir = S
		local _, combo = anim(A, "combo")
		if combo then combo.Looped = true end
		local base = V.cf
		for i = 1, 14 do
			if not wait_(my, 0.24) then return end
			impact(h, i == 14)
			ring(h, i == 14 and 16 or 4)
			local turn = CFrame.Angles(0, math.rad(i % 2 == 0 and 6 or -6), 0)
			if not move(my, {{V, CFrame.new(h) * turn * CFrame.new(-h) * base}}, 0.06) then return end
		end
		if combo then combo.Looped = false end

		die(V)
		anim(A, "idle")
		if not wait_(my, 1) then return end
		if not move(my, {{A, face(Vector3.new(spot.X, O.Y + A.h, spot.Z) + back * 2, h)}}, 0.8) then return end
		if wait_(my, 3) then cleanup(killed) end
		return
	end

	-- 1. 走近抓脖子
	if not walk(my, A, at(A, -0.3, F), 1.4) then return end
	anim(A, "grab")
	if not move(my, {{V, at(V, 1.6, -F, -8, V.h + 1.3)}}, 0.45) then return end
	if not wait_(my, 0.6) then return end

	-- 2. 砸地
	anim(A, "slam")
	if not move(my, {{V, at(V, 2.3, -F, 90, 0.7)}}, 0.22) then return end
	V.grounded = true
	impact(V.root.Position, false)
	if not wait_(my, 0.6) then return end

	-- 3. 连续拳击
	local len = anim(A, "combo") or 1.8
	for i = 1, math.clamp(math.floor(len / 0.3), 3, 12) do
		if not wait_(my, 0.3) then return end
		impact(V.root.Position + Vector3.new(0, 0.7, 0))
	end

	-- 4. 起身互打
	V.grounded = false
	stopAnims(A)
	if not move(my, {{V, at(V, 1.6, -F)}, {A, at(A, -1.4, F)}}, 0.8) then return end
	local function ground(a, p) return Vector3.new(p.X, O.Y + a.h, p.Z) end
	local function face(p, q) local d = Vector3.new(q.X - p.X, 0, q.Z - p.Z)
			if d.Magnitude < 0.1 then d = F end
			return CFrame.lookAt(p, p + d) end

	-- x 出手，y 挨打并后退
	local function strike(x, y, push, side)
		local d = (y.cf.Position - x.cf.Position) * Vector3.new(1, 0, 1)
		d = d.Magnitude > 0.01 and d.Unit or F
		local xp = x.cf.Position + d * push * 0.8
		local yp = y.cf.Position + d * push
		local head = y.model:FindFirstChild("Head")
		if head then impact(head.Position) end
		local tilt = CFrame.Angles(math.rad(18), math.rad(16 * side), 0)
		if not move(my, {{x, face(xp, yp)}, {y, face(yp, xp) * tilt}}, 0.1) then return false end
		return move(my, {{y, face(yp, xp)}}, 0.12)
	end

	local rounds = {{A,V,"combo",1}, {A,V,"kick",-1}, {V,A,"combo",-1}, {V,A,"kick",1},
		{A,V,"combo",1}, {V,A,"combo",1}, {A,V,"kick",-1}}
	for _, r in ipairs(rounds) do
		local x, y, kind, side = r[1], r[2], r[3], r[4]
		-- 绕着对手侧移，再冲上去
		local d = (x.cf.Position - y.cf.Position) * Vector3.new(1, 0, 1)
		d = d.Magnitude > 0.01 and d.Unit or -F
		d = CFrame.Angles(0, math.rad(35 * side), 0):VectorToWorldSpace(d)
		local dist = kind == "kick" and KICK_DIST + 0.4 or 2.5
		local xp = ground(x, y.cf.Position + d * dist)
		anim(x, "walk")
		if not move(my, {{x, face(xp, y.cf.Position)}, {y, face(y.cf.Position, xp)}}, 0.3) then return end

		local len = anim(x, kind)
		if kind == "kick" then
			if not wait_(my, (len or 1) * KICK_HIT) then return end
			if not strike(x, y, 2.5, side) then return end
			if not wait_(my, math.min((len or 1) * (1 - KICK_HIT), 0.5)) then return end
		else
			for i = 1, 3 do
				if not wait_(my, 0.2) then return end
				if not strike(x, y, 0.7, i % 2 == 0 and 1 or -1) then return end
			end
		end
		stopAnims(x)
	end

	-- 拉开回到终结位置
	anim(A, "walk") anim(V, "walk")
	if not move(my, {{V, at(V, 1.6, -F)}, {A, at(A, -1.4, F)}}, 0.6) then return end
	stopAnims(A) stopAnims(V)

	-- 5. 上勾拳击倒
	local ulen = anim(A, "upper") or 0.8
	if not wait_(my, math.min(ulen * 0.4, 0.8)) then return end
	impact(V.model.Head.Position)
	if not move(my, {{V, at(V, 3, -F, 25, V.h + 1.5)}}, 0.25) then return end
	if not move(my, {{V, at(V, 4, -F)}}, 0.2) then return end
	local flen, fall = anim(V, "fall")
	V.grounded = true
	if flen then
		-- 后台定住倒地姿势，不阻塞后面的流程
		task.delay(math.max(flen - 0.1, 0.1), function()
			if alive(my) then fall:AdjustSpeed(0) end
		end)
	else
		if not move(my, {{V, at(V, 5, -F, 90, 0.7)}}, 0.3) then return end
	end
	impact(V.root.Position)
	stopAnims(A)
	if not wait_(my, 3) then return end -- 倒地后停 3 秒再走过去

	-- 6. 走过去踢脸
	local head = V.model.Head.Position
	local function beside(d)
		local p = Vector3.new(head.X, O.Y + A.h, head.Z) + S * d
		return CFrame.lookAt(p, p - S)
	end
	if not walk(my, A, beside(4), 2.5) then return end
	if not walk(my, A, beside(KICK_DIST), 1.5) then return end
	camDir = (-F + S * 0.5).Unit
	if not wait_(my, 0.7) then return end
	local klen = anim(A, "kick") or 1
	if not wait_(my, klen * KICK_HIT) then return end
	local h = V.model:FindFirstChild("Head")
	local gone = V.tracks.headless
	if h and gone and gone.Length > 0 then
		impact(h.Position, true)
		gone:Play(0) -- 叠加在倒地动作上，不停掉其他动画
	elseif h then
		impact(h.Position, true)
		local list = {h}
		for _, v in ipairs(h:GetDescendants()) do table.insert(list, v) end
		for _, acc in ipairs(V.model:GetChildren()) do
			local handle = acc:IsA("Accessory") and acc:FindFirstChild("Handle")
			local att = handle and handle:FindFirstChildOfClass("Attachment")
			if att and h:FindFirstChild(att.Name) then table.insert(list, handle) end
		end
		for _, v in ipairs(list) do
			if v:IsA("BasePart") or v:IsA("Decal") then
				local old = v.Transparency
				v.Transparency = 1
				table.insert(restore, function() v.Transparency = old end)
			end
		end
	end
	if not wait_(my, klen * (1 - KICK_HIT) + 1) then return end
	die(V) -- 踩完头死亡
	if wait_(my, 3) then cleanup(killed) end
end

-- 提前加载动画，避免双方开演时间差太多
task.spawn(function()
	local list = {}
	for _, id in pairs(ID) do
		local an = Instance.new("Animation")
		an.AnimationId = "rbxassetid://" .. id
		table.insert(list, an)
	end
	pcall(function() game:GetService("ContentProvider"):PreloadAsync(list) end)
end)

---------------- 无碰撞 ----------------
local function setNoCollision(character)
	if not character then return end
	for _, v in ipairs(character:GetDescendants()) do
		if v:IsA("BasePart") then
			if noCollisionEnabled then
				if originalCanCollide[v] == nil then originalCanCollide[v] = v.CanCollide end
				v.CanCollide = false
			elseif originalCanCollide[v] ~= nil then
				v.CanCollide = originalCanCollide[v]
			end
		end
	end
end

local function watch(player)
	player.CharacterAdded:Connect(function(c)
		task.wait(0.2)
		if noCollisionEnabled then setNoCollision(c) end
	end)
end
for _, p in ipairs(Players:GetPlayers()) do if p ~= LP then watch(p) end end
Players.PlayerAdded:Connect(watch)

---------------- 界面 ----------------
local gui = Instance.new("ScreenGui")
gui.Name, gui.ResetOnSpawn, gui.DisplayOrder = "R15FightUI", false, 999
local parent = (gethui and gethui()) or LP:WaitForChild("PlayerGui")
local old = parent:FindFirstChild(gui.Name)
if old then old:Destroy() end
gui.Parent = parent

local container = Instance.new("Frame")
container.Size, container.Position = UDim2.fromOffset(180, 200), UDim2.new(0, 10, 0.2, 0)
container.BackgroundTransparency = 1
container.Parent = gui

local panel = Instance.new("ScrollingFrame")
panel.Size = UDim2.fromScale(1, 1)
panel.BackgroundTransparency, panel.BorderSizePixel, panel.ScrollBarThickness = 1, 0, 4
panel.CanvasSize, panel.AutomaticCanvasSize = UDim2.new(), Enum.AutomaticSize.Y
panel.Parent = container

local function makeButton(parentObj, text, size, pos)
	local b = Instance.new("TextButton")
	b.Size, b.Position, b.Text = size, pos, text
	b.BackgroundColor3 = Color3.fromRGB(30, 30, 36)
	b.TextColor3 = Color3.new(1, 1, 1)
	b.Font, b.TextSize = Enum.Font.GothamBold, 15
	b.Parent = parentObj
	Instance.new("UICorner", b)
	return b
end

local orb = makeButton(container, "⚔", UDim2.fromOffset(40, 40), UDim2.new())
orb.Visible = false
local expanded = true
local side -- 右侧栏，后面创建
local function setExpanded(v)
	expanded = v
	panel.Visible, orb.Visible = v, not v
	if side then side.Visible = v end
	container.Size = v and UDim2.fromOffset(180, 200) or UDim2.fromOffset(40, 40)
end
orb.Activated:Connect(function() setExpanded(true) end)

local selector = Instance.new("Frame")
selector.Size, selector.AnchorPoint = UDim2.fromOffset(220, 280), Vector2.new(0.5, 0.5)
selector.Position = UDim2.fromScale(0.5, 0.5)
selector.BackgroundColor3 = Color3.fromRGB(20, 20, 26)
selector.Visible = false
selector.Parent = gui
Instance.new("UICorner", selector)

game:GetService("UserInputService").InputBegan:Connect(function(input, processed)
	if processed or not expanded or selector.Visible then return end
	local t = input.UserInputType
	if t == Enum.UserInputType.MouseButton1 or t == Enum.UserInputType.Touch then
		local p, a, z = input.Position, container.AbsolutePosition, container.AbsoluteSize
		-- 点右侧栏里面不算点外面
		local onSide = false
		if side then
			local sa, sz = side.AbsolutePosition, side.AbsoluteSize
			onSide = p.X >= sa.X and p.X <= sa.X + sz.X and p.Y >= sa.Y and p.Y <= sa.Y + sz.Y
		end
		if not onSide and (p.X < a.X or p.X > a.X + z.X or p.Y < a.Y or p.Y > a.Y + z.Y) then setExpanded(false) end
	end
end)

makeButton(selector, "选择对手  ✕", UDim2.new(1, -12, 0, 32), UDim2.fromOffset(6, 4))
	.Activated:Connect(function() selector.Visible = false end)

local selList = Instance.new("ScrollingFrame")
selList.Size, selList.Position = UDim2.new(1, -12, 1, -44), UDim2.fromOffset(6, 40)
selList.BackgroundTransparency, selList.ScrollBarThickness = 1, 4
selList.CanvasSize, selList.AutomaticCanvasSize = UDim2.new(), Enum.AutomaticSize.Y
selList.Parent = selector

local function refresh()
	for _, c in ipairs(selList:GetChildren()) do c:Destroy() end
	local y = 0
	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= LP then
			local b = makeButton(selList, plr.Name, UDim2.new(1, 0, 0, 36), UDim2.fromOffset(0, y))
			if plr == pvpTarget then b.BackgroundColor3 = Color3.fromRGB(80, 140, 80) end
			b.Activated:Connect(function()
				pvpTarget, pvpArmed = plr, true
				refresh()
			end)
			y += 40
		end
	end
	if y == 0 then makeButton(selList, "没有其他玩家", UDim2.new(1, 0, 0, 36), UDim2.new()) end
end

local function button(text, order, onClick)
	local b = makeButton(panel, text, UDim2.fromOffset(170, 40), UDim2.fromOffset(5, order * 46))
	b.Activated:Connect(function() onClick(b) end)
end

button("▶ 开始演出", 0, function() task.spawn(play) end)
button("模式：我打假人", 1, function(b)
	cleanup()
	mode = 3 - mode
	b.Text = mode == 1 and "模式：我打假人" or "模式：我当假人"
end)
button("■ 停止", 2, function() cleanup() end)
button("联机模式：关", 3, function(b)
	pvpEnabled, pvpArmed = not pvpEnabled, true
	b.Text = pvpEnabled and "联机模式：开" or "联机模式：关"
	selector.Visible = pvpEnabled
	if pvpEnabled then refresh() end
end)
button("无碰撞：关", 4, function(b)
	noCollisionEnabled = not noCollisionEnabled
	b.Text = noCollisionEnabled and "无碰撞：开" or "无碰撞：关"
	for _, p in ipairs(Players:GetPlayers()) do setNoCollision(p.Character) end
	if not noCollisionEnabled then originalCanCollide = {} end
end)
button("假人显示：开", 5, function(b)
	dummyVisible = not dummyVisible
	b.Text = dummyVisible and "假人显示：开" or "假人显示：关"
	applyDummyVisibility()
end)

---------------- 设置 ----------------
local settings = Instance.new("Frame")
settings.AnchorPoint, settings.Position = Vector2.new(0.5, 0.5), UDim2.fromScale(0.5, 0.5)
settings.Size = UDim2.fromOffset(220, 100)
settings.BackgroundColor3 = Color3.fromRGB(20, 20, 26)
settings.Visible = false
settings.Parent = gui
Instance.new("UICorner", settings)

local deathBtn = makeButton(settings, "结束后死亡：开", UDim2.new(1, -16, 0, 40), UDim2.fromOffset(8, 8))
deathBtn.Activated:Connect(function()
	deathEnabled = not deathEnabled
	deathBtn.Text = deathEnabled and "结束后死亡：开" or "结束后死亡：关"
end)
makeButton(settings, "关闭", UDim2.new(1, -16, 0, 40), UDim2.fromOffset(8, 52))
	.Activated:Connect(function() settings.Visible = false end)

button("⚙ 设置", 6, function() settings.Visible = not settings.Visible end)

---------------- 右侧：击杀效果（单选） ----------------
side = Instance.new("ScrollingFrame")
side.AnchorPoint, side.Position = Vector2.new(1, 0), UDim2.new(1, -10, 0.15, 0)
side.Size = UDim2.new(0, 160, 0.65, 0)
side.BackgroundTransparency, side.BorderSizePixel, side.ScrollBarThickness = 1, 0, 4
side.CanvasSize, side.AutomaticCanvasSize = UDim2.new(), Enum.AutomaticSize.Y
side.Parent = gui

local effects = {
	{"hero", "无敌少侠"}, {"low", "低空少侠"}, {"sword", "挥剑模式"}, {"smash", "砸头模式"}, {"gun", "开枪模式"},
}
for i, name in ipairs(FINISHERS) do
	table.insert(effects, {i, name})
end
local current, effectButtons = nil, {}

local function select(key)
	cleanup()
	current = current ~= key and key or nil -- 再点一次就关掉
	heroLow = current == "low"
	hero, sword = current == "hero" or heroLow, current == "sword"
	smash, gunMode = current == "smash", current == "gun"
	finisher = type(current) == "number" and current or 0
	for _, item in ipairs(effects) do
		local on = current == item[1]
		local b = effectButtons[item[1]]
		b.Text = item[2] .. (on and "：开" or "：关")
		b.BackgroundColor3 = on and Color3.fromRGB(80, 140, 80) or Color3.fromRGB(30, 30, 36)
	end
end

for i, item in ipairs(effects) do
	local b = makeButton(side, item[2] .. "：关", UDim2.fromOffset(150, 40), UDim2.fromOffset(0, (i - 1) * 46))
	effectButtons[item[1]] = b
	b.Activated:Connect(function() select(item[1]) end)
end

---------------- 联机触发 ----------------
RunService.Heartbeat:Connect(function()
	if playing then return end
	local c = LP.Character
	local root = c and c:FindFirstChild("HumanoidRootPart")
	local hum = c and c:FindFirstChildOfClass("Humanoid")
	if not root or not hum then return end
	if hum.FloorMaterial ~= Enum.Material.Air then
		lastGroundY = root.Position.Y - hum.HipHeight - root.Size.Y / 2
	end
	local tc = pvpTarget and pvpTarget.Character
	local other = tc and tc:FindFirstChild("HumanoidRootPart")
	if not pvpEnabled or not other or hum.Health <= 0 then return end
	local dist = (root.Position - other.Position).Magnitude
	if dist > PVP_RANGE + 3 then
		pvpArmed = true -- 分开后才能再次触发
	elseif pvpArmed and dist <= PVP_RANGE then
		pvpArmed = false
		task.spawn(play, pvpTarget)
	end
end)

LP.CharacterAdded:Connect(function(c)
	cleanup()
	task.wait(0.2)
	if noCollisionEnabled then setNoCollision(c) end
end)
