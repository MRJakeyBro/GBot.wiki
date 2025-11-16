This is the main template nextbot for making new gbots,
if anything here you don't understand or are not sure about its either in the [gmod wiki](https://wiki.facepunch.com/gmod) or on the [gbot variables and functions page](https://github.com/MRJakeyBro/GBot/wiki/GBot-functions-and-variables).

```lua
--these top two lines are required and should be used in every gbot script
if not GBOT then return end
AddCSLuaFile()

--this defines the base entity, the name of the ent in the spawnmenu and whether or not its spawnable
ENT.Base		= "base_gbot"
ENT.PrintName	= "Antlion"
ENT.Spawnable	= true

--this is the gbot's teams, this is usually used for others targeting itself
ENT.Teams = {"GBOT_EVIL", "GBOT_ALIEN"}

--this is mainly used for sight line and possesion things
ENT.EyeHeight = 24

--this replaces #npc_gbot_template for when you get killed by one
if CLIENT then
	language.Add( "npc_gbot_template", "Antlion Template [GBOT]" )
end

--this runs when the script is first loaded / when the entity is spawned
function ENT:Initialize()
	--sets the model to an antlion model and randomizes its skin
	self:SetModel( "models/AntLion.mdl" )
	self:SetSkin(math.random(0, self:SkinCount()-1))

	--this sets the health and blood color NOT required
	self:SetHealth( 30 )
	if SERVER then
		self:SetMaxHealth( 30 )
		self:SetBloodColor( BLOOD_COLOR_ANTLION )
	end
end

--this is some stuff for the antlion system NOT required
ENT.soundtick = 100
ENT.stunned = false
ENT.scared = 0

--this is a shared function used by the Tick and PossessedTick functions
function ENT:SharedMove(jump)
	--if it has a target goal
	if self.TargetPos then
		--if it wants to jump
		if jump then
			--get the direction to go
			local dir = self.TargetPos - self:GetPos()

			--avoid jumping into eachover
			for _, ent in ipairs(ents.FindInSphere( self:GetPos(), 64 )) do
				dir = dir + (self:GetPos()-ent:GetPos()):GetNormalized()/8
			end

			dir = Vector(dir.X, dir.Y, 0):GetNormalized()

			--jump towards the targetPos
			self:SetAngles( dir:Angle() )
			self.loco:JumpAcrossGap( self:GetPos() + dir * 768, dir )
			
			--wait till on ground
			coroutine.wait(0.2)
			while not self:IsOnGround() do
				coroutine.wait(0.01)
			end
		else
			--set self anim to the run anim, GBOT function
			self:Activity( ACT_RUN )

			--move towards targetPos with accel 1600 speed 300
			self:Step( self.TargetPos, {
				Acceleration = 1600,
				Speed = 300,
				Debug = true
			})

			--if its are close to the targetPos then get rid of targetPos
			if self.TargetPos:Distance(self:GetPos()) < 64 then
				self.TargetPos = nil
			end
		end
	else
		--set self anim to the idle anim, GBOT function
		self:Activity( ACT_IDLE )

		--check for bugbait
		local bait = sound.GetLoudestSoundHint( SOUND_BUGBAIT, self:GetPos() )

		--if found bugbait then become less scared and move towards bugbait smell / sound
		if bait then
			self.TargetPos = bait.origin
			self.scared = self.scared - 3
		end
	end
end

--this is a shared function used by the Tick and PossessedTick functions
function ENT:Attack(target)
	--set self anim to the attacking anim and play an antlion attack sound
	self:Activity( ACT_MELEE_ATTACK1 ) --GBOT function
	self:EmitSound( "npc/antlion/attack_single" .. math.random(1, 3) .. ".wav", 75 )

	--wait 0.5 seconds while checking if stunned to cancel
	for i = 1, 50 do
		coroutine.wait(0.01)
		if self.stunned then return end
	end

	--damaging the target
	if IsValid(target) then
		if target:GetPos():Distance(self:GetPos()) < 96 then
			self:DealDamage( target, 5, DMG_SLASH )
		end
	end

	--wait 0.5 seconds while checking if stunned to cancel
	for i = 1, 50 do
		coroutine.wait(0.01)
		if self.stunned then return end
	end
end

--this is a shared function used by the Tick and PossessedTick functions
function ENT:StunDetectHandle()
	if self.stunned then
		--set self anim to the idle anim, GBOT function
		self:Activity( ACT_IDLE )

		--play sequence and wait for it to be done
		self:PlaySequenceAndWait( "Flip1", 1 )
		self:ResetSequenceInfo()

		--set self anim to the idle anim, GBOT function
		self:Activity( ACT_IDLE )
		self.stunned = false
	end
end

--this runs every 0.01 seconds while NOT possesed / controlled, base gbot function
function ENT:Tick()
	--check for being stuck and if so then handle it
	self:StunDetectHandle()

	--tick down scared and sound times
	self.scared = self.scared - 1
	self.soundtick = self.soundtick - 1

	--targeting enemys in team human or zombie, accounting for health and line of sight (LOS) with a modifier that checks for players holding bugbait
	local target = self:GetBestTarget( {TargetClass = {}, TargetTeams = {"GBOT_HUMAN", "GBOT_ZOMBIE"}, Health = true, LOS = true,  ScoreMod = function(ent, score)
		if ent:IsPlayer() and ent:HasWeapon( "weapon_bugbait" ) then
			return score, false
		end

		return score
	end})

	--if soundtick is lesser than zero randomize soundtick and play a sound
	if self.soundtick <= 0 then
		self.soundtick = math.random(100, 300)
		self:EmitSound( "npc/antlion/idle" .. math.random(1, 5) .. ".wav", 75 )
	end

	--if found a target and isn't scared from thumpers, move set targetPos to target and attack if nearby
	if IsValid(target) and self.scared <= 0 then
		self.TargetPos = target:GetPos()
		if target:GetPos():Distance(self:GetPos()) < 96 then
			self:Attack(target)
		end
	end

	--check for thumper sounds if so get a new targetPos and set scared to 100 (1S)
	local thump = sound.GetLoudestSoundHint( SOUND_THUMPER, self:GetPos() )
	if thump then
		local dir = self:GetPos()-thump.origin
		dir:Normalize()
		
		self.TargetPos = thump.origin + dir * 640

		self.scared = 100
	end

	--make jump var
	local jump = false

	--handling when to jump
	if self.TargetPos then
		jump = (self:GetPos():Distance(self.TargetPos) > 1000 and (self.TargetPos-self:GetPos()).Z < 128) or ((self.TargetPos-self:GetPos()).Z > 128 and (self.TargetPos-self:GetPos()).Z < 256 and self:GetPos():Distance(self.TargetPos) > 128 and self:GetPos():Distance(self.TargetPos) < 512)
	end

	--calling SharedMove
	self:SharedMove(jump and math.random(1, 100) == 1)
end

--this runs every 0.01 seconds while BEING possesed / controlled, base gbot function
function ENT:PossessedTick( moveDir, plr )
	--check for being stuck and if so then handle it
	self:StunDetectHandle()

	--if pressing M1 then attack with the same target system as targeting in normal Tick
	if plr:KeyDown( IN_ATTACK ) then
		self:Attack(self:GetBestTarget( {TargetClass = {}, TargetTeams = {"GBOT_HUMAN", "GBOT_ZOMBIE"}, Health = true, LOS = true} ))
	end

	--if move dir is big enough then set targetPos to go towards move dir
	if moveDir:Length() <= 0.2 then
		self.TargetPos = nil
	else
		self.TargetPos = self:GetPos() + moveDir*64
	end

	--calling SharedMove
	self:SharedMove(plr:KeyDown( IN_JUMP ))
end

--on damage play damage sound
function ENT:OnTakeDamage()
	self:EmitSound( "npc/antlion/pain" .. math.random(1, 2) .. ".wav", 75 )
end

--on gravpunt start stunned
function ENT:GravGunPunt( plr )
	if self.stunned then return false end
	self.stunned = true
	return true
end

--register gbot[ENT | ent's class / filename | ent's category]
GBOT.AddNextbot(ENT, "npc_gbot_template", "template")
```

Here is an uncommented version in-case you want it:

```lua
if not GBOT then return end
AddCSLuaFile()

ENT.Base		= "base_gbot"
ENT.PrintName	= "Antlion"
ENT.Spawnable	= true

ENT.Teams = {"GBOT_EVIL", "GBOT_ALIEN"}
ENT.EyeHeight = 24

if CLIENT then
	language.Add( "npc_gbot_template", "Antlion Template [GBOT]" )
end

function ENT:Initialize()
	self:SetModel( "models/AntLion.mdl" )
	self:SetSkin(math.random(0, self:SkinCount()-1))

	self:SetHealth( 30 )
	if SERVER then
		self:SetMaxHealth( 30 )
		self:SetBloodColor( BLOOD_COLOR_ANTLION )
	end
end

ENT.soundtick = 100
ENT.stunned = false
ENT.scared = 0

function ENT:SharedMove(jump)
	if self.TargetPos then
		if jump then
			local dir = self.TargetPos - self:GetPos()

			for _, ent in ipairs(ents.FindInSphere( self:GetPos(), 64 )) do
				dir = dir + (self:GetPos()-ent:GetPos()):GetNormalized()/8
			end

			dir = Vector(dir.X, dir.Y, 0):GetNormalized()

			self:SetAngles( dir:Angle() )
			self.loco:JumpAcrossGap( self:GetPos() + dir * 768, dir )
			
			coroutine.wait(0.2)
			while not self:IsOnGround() do
				coroutine.wait(0.01)
			end
		else
			self:Activity( ACT_RUN )

			self:Step( self.TargetPos, {
				Acceleration = 1600,
				Speed = 300,
				Debug = true
			})

			if self.TargetPos:Distance(self:GetPos()) < 64 then
				self.TargetPos = nil
			end
		end
	else
		self:Activity( ACT_IDLE )

		local bait = sound.GetLoudestSoundHint( SOUND_BUGBAIT, self:GetPos() )

		if bait then
			self.TargetPos = bait.origin
			self.scared = self.scared - 3
		end
	end
end

function ENT:Attack(target)
	self:Activity( ACT_MELEE_ATTACK1 ) --GBOT function
	self:EmitSound( "npc/antlion/attack_single" .. math.random(1, 3) .. ".wav", 75 )

	for i = 1, 50 do
		coroutine.wait(0.01)
		if self.stunned then return end
	end

	if IsValid(target) then
		if target:GetPos():Distance(self:GetPos()) < 96 then
			self:DealDamage( target, 5, DMG_SLASH )
		end
	end

	for i = 1, 50 do
		coroutine.wait(0.01)
		if self.stunned then return end
	end
end

function ENT:StunDetectHandle()
	if self.stunned then
		self:Activity( ACT_IDLE )

		self:PlaySequenceAndWait( "Flip1", 1 )
		self:ResetSequenceInfo()

		self:Activity( ACT_IDLE )
		self.stunned = false
	end
end

function ENT:Tick()
	self:StunDetectHandle()

	self.scared = self.scared - 1
	self.soundtick = self.soundtick - 1

	local target = self:GetBestTarget( {TargetClass = {}, TargetTeams = {"GBOT_HUMAN", "GBOT_ZOMBIE"}, Health = true, LOS = true,  ScoreMod = function(ent, score)
		if ent:IsPlayer() and ent:HasWeapon( "weapon_bugbait" ) then
			return score, false
		end

		return score
	end})

	if self.soundtick <= 0 then
		self.soundtick = math.random(100, 300)
		self:EmitSound( "npc/antlion/idle" .. math.random(1, 5) .. ".wav", 75 )
	end

	if IsValid(target) and self.scared <= 0 then
		self.TargetPos = target:GetPos()
		if target:GetPos():Distance(self:GetPos()) < 96 then
			self:Attack(target)
		end
	end

	local thump = sound.GetLoudestSoundHint( SOUND_THUMPER, self:GetPos() )
	if thump then
		local dir = self:GetPos()-thump.origin
		dir:Normalize()
		
		self.TargetPos = thump.origin + dir * 640

		self.scared = 100
	end

	local jump = false

	if self.TargetPos then
		jump = (self:GetPos():Distance(self.TargetPos) > 1000 and (self.TargetPos-self:GetPos()).Z < 128) or ((self.TargetPos-self:GetPos()).Z > 128 and (self.TargetPos-self:GetPos()).Z < 256 and self:GetPos():Distance(self.TargetPos) > 128 and self:GetPos():Distance(self.TargetPos) < 512)
	end

	self:SharedMove(jump and math.random(1, 100) == 1)
end

function ENT:PossessedTick( moveDir, plr )
	self:StunDetectHandle()

	if plr:KeyDown( IN_ATTACK ) then
		self:Attack(self:GetBestTarget( {TargetClass = {}, TargetTeams = {"GBOT_HUMAN", "GBOT_ZOMBIE"}, Health = true, LOS = true} ))
	end

	if moveDir:Length() <= 0.2 then
		self.TargetPos = nil
	else
		self.TargetPos = self:GetPos() + moveDir*64
	end

	self:SharedMove(plr:KeyDown( IN_JUMP ))
end

function ENT:OnTakeDamage()
	self:EmitSound( "npc/antlion/pain" .. math.random(1, 2) .. ".wav", 75 )
end

function ENT:GravGunPunt( plr )
	if self.stunned then return false end
	self.stunned = true
	return true
end

GBOT.AddNextbot(ENT, "npc_gbot_template", "template")
```