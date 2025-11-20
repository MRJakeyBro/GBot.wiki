This is a very basic nextbot that recreates bendy from batim the addon page is: https://steamcommunity.com/sharedfiles/filedetails/?id=3601929992
```lua
if not GBOT then return end
AddCSLuaFile()

ENT.Base		= "base_gbot"
ENT.PrintName	= "Bendy [GBOT]"
ENT.Spawnable	= true

ENT.Teams = {"GBOT_EVIL"}
ENT.EyeHeight = 96

if CLIENT then
	language.Add( "npc_gbot_bendy", "Bendy [GBOT]" )
end

function ENT:Initialize()
	self:SetModel( "models/llfredbearll/inkbendy/inkbendy.mdl" )

	self:SetHealth(1e9)

	self:SetCollisionBounds( Vector(-32,-32,0), Vector(32,32,150) )
	self:SetModelScale(0.35)

	for _, plr in pairs(player.GetAll()) do plr:EmitSound("bendy/bendynewspawn.wav") end

	self.IdleLoop = CreateSound(self.Entity,"bendy/bendyidle.wav")
	self.Ambience = CreateSound(self.Entity,"bendy/bendyambience.wav")
	self.NearAmbience = CreateSound(self.Entity,"bendy/bendynearambience.wav", 100, 100)
	self.ChaseLoopBreath = CreateSound(self.Entity,"bendy/bendyrunbreathing.wav", 100, 100)

	self.Ambience:Play()
	self.IdleLoop:Play()

	self.spawning = true
end

function ENT:SharedMove()
	if self.TargetPos then
		local func_door = ents.FindInSphere(self:GetPos(), 60)
		for _, d in ipairs(func_door or {}) do
			if (d:GetClass() == "func_door" or d:GetClass() == "func_door_rotating" or d:GetClass() == "prop_door_rotating") and self:Visible(d) then
				d:Fire("Unlock", "", 0)
				d:Fire("Open", "", 0.01)
			end
		end

		local entstoattack = ents.FindInSphere(self:GetPos(), 60)
		for _, p in ipairs(entstoattack or {}) do
			if p:GetClass() == "prop_physics" or p:GetClass() == "func_physbox" or p:GetClass() == "func_breakable" then
				if p:IsValid() then
					local phys = p:GetPhysicsObject()
					if phys:IsValid() then
						phys:ApplyForceOffset(self:GetForward():GetNormalized()*150000 + Vector(0, 0, 16), self:GetPos())
					end
				end
			end

			if !p:IsNPC() and !p:IsNextBot() then
				p:TakeDamage(1e9, self)
			end
		end

		if self.Chase then
			if not self.NearAmbience:IsPlaying() then
				self.NearAmbience:Play()
				self.ChaseLoopBreath:Play()
			end

			self:Sequence("run")

			self:Step( self.TargetPos, {
				Acceleration = 900,
				Speed = 250
			})
		else
			self.NearAmbience:Stop()
			self.ChaseLoopBreath:Stop()

			local far = false

			for _, plr in ipairs(player.GetAll()) do
				plr:StopSound( "bendy_music" )

				if plr:GetPos():Distance(self:GetPos()) > 512 then
					far = true
				end
			end

			if far then
				self:Sequence("walk", 2.088)

				self:Step( self.TargetPos, {
					Acceleration = 400,
					Speed = 48
				})

				if self.TargetPos:Distance(self:GetPos()) < 96 then
					self.TargetPos = nil
					for _, plr in ipairs(player.GetAll()) do
						plr:StopSound( "bendy_music" )
					end
				end
			else
				self:Sequence("walk")
				
				self:Step( self.TargetPos, {
					Acceleration = 400,
					Speed = 23
				})
			end
		end

		if self.TargetPos and self.TargetPos:Distance(self:GetPos()) < 64 then
			self.TargetPos = nil
			for _, plr in ipairs(player.GetAll()) do plr:StopSound( "bendy_music" ) end
		end
	else
		self:Sequence("search")
	end
end

function ENT:Teleport()
	local i = 0
	while true do
		i = i + 1
		if i > 1000 then
			break
		end

		--self:SetPos()
	end
end

function ENT:Tick()
	if self.spawning == true then
		self.spawning = false
		self:PlaySequenceAndWait("spawn")
	end

	local target = self:GetBestTarget( {TargetClass = {"player"}, Health = true, LOS = true})

	if self.tsls then
		self.tsls = self.tsls + .01
	end

	if self.tsls and self.tsls > 60 then
		self.lastTarget = nil
	end

	if IsValid(target) then
		self.tsls = 0

		self.lastTarget = target

		if not self.Chase then
			self:MusicStartFunction()
			self:PlaySequenceAndWait("scream")
		end

		self.Chase = true

		self.TargetPos = target:GetPos()

		if self:GetPos():Distance(target:GetPos()) < 75 then
			if target:IsPlayer() then
				target:ExitVehicle()
				target:GodDisable()
			end

			target:TakeDamage(1e9, self)

			local sounds = {"bendy/kill1.wav", "bendy/kill2.wav", "bendy/kill3.wav"}

			target:EmitSound( sounds[math.random(1,3)] )
		end
	else
		if self.TargetPos then
			if not util.IsInWorld(self.TargetPos+Vector(0, 0, 8)) then self.TargetPos = nil end
		end

		if not self.TargetPos then
			self.Chase = false
			local i = 0

			while (not self.TargetPos) or (not util.IsInWorld(self.TargetPos+Vector(0, 0, 8))) do
				i = i + 1
				if i > 1000 then break end
				if IsValid(self.lastTarget) then
					self.TargetPos = self.lastTarget:GetPos() + Vector(math.random(-256, 256), math.random(-256, 256), 0):GetNormalized()*256
				else
					self.TargetPos = self:GetPos() + Vector(math.random(-256, 256), math.random(-256, 256), 0):GetNormalized()*1024
				end
			end

			local tr = util.TraceLine({
				start = self.TargetPos,
				endpos = self.TargetPos - Vector(0, 0, 2048),
				filter = {"worldspawn"},
				whitelist = true,
				mask = MASK_NPCSOLID
			})

			if tr.Hit then
				self.TargetPos = tr.HitPos
			end
		end

		if not self.Chase then
			local snd = sound.GetLoudestSoundHint( SOUND_PLAYER, self:GetPos() )
			if snd then
				self.TargetPos = snd.origin
				if not self.lastTarget then
					self.lastTarget = snd.owner
					self.tsls = 0
				end
			end
		end
	end

	self:SharedMove()
end

function ENT:PossessedTick(moveDir, plr)
	local target = self:GetBestTarget( {TargetClass = {"player"}, Health = true, LOS = true})

	if IsValid(target) then
		if self:GetPos():Distance(target:GetPos()) < 75 then
			if target:IsPlayer() then
				target:ExitVehicle()
				target:GodDisable()
			end

			target:TakeDamage(1e9, self)

			local sounds = {"bendy/kill1.wav", "bendy/kill2.wav", "bendy/kill3.wav"}

			target:EmitSound( sounds[math.random(1,3)] )
		end
	end

	if moveDir:Length() <= 0.2 then
		self.TargetPos = nil
	else
		self.TargetPos = self:GetPos() + moveDir*64
	end

	self.Chase = plr:KeyDown(IN_SPEED)
	self:SharedMove()
end

function ENT:MusicStartFunction()
	sound.Add( {
		name = "bendy_music",
		channel = CHAN_STATIC,
		volume = 1,
		level = 100,
		pitch = 100,
		sound = "bendy/bendymusic.wav"
	} )
	
	for _, plr in ipairs(player.GetAll()) do
		plr:StopSound( "bendy_music" )
		plr:EmitSound( "bendy_music" )
	end
end

function ENT:OnRemove()
	for _, plr in ipairs(player.GetAll()) do plr:StopSound( "bendy_music" ) end
	self.Ambience:Stop()
	self.IdleLoop:Stop()
	self.NearAmbience:Stop()
	self.ChaseLoopBreath:Stop()
end

GBOT.AddNextbot(ENT, "npc_gbot_bendy", "BATIM")
```