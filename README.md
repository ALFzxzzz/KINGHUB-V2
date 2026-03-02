-- KINGHUB v2 | Mobile Friendly
local P=game:GetService("Players")
local RS=game:GetService("RunService")
local UIS=game:GetService("UserInputService")
local LP=P.LocalPlayer
local Cam=workspace.CurrentCamera
local Char=LP.Character or LP.CharacterAdded:Wait()
LP.CharacterAdded:Connect(function(c) Char=c end)

pcall(function()
	local cg=game:GetService("CoreGui")
	if cg:FindFirstChild("KHv2") then cg.KHv2:Destroy() end
	if LP.PlayerGui:FindFirstChild("KHv2") then LP.PlayerGui.KHv2:Destroy() end
end)

local SG=Instance.new("ScreenGui")
SG.Name="KHv2"
SG.ResetOnSpawn=false
SG.DisplayOrder=999
SG.IgnoreGuiInset=true
pcall(function() if syn then syn.protect_gui(SG) end end)
local ok=pcall(function()
	if gethui then SG.Parent=gethui() else SG.Parent=game:GetService("CoreGui") end
end)
if not ok then SG.Parent=LP.PlayerGui end

local KEY="KINGHUB-V2-2025"
local verified=false
local ST={god=false,jump=false,noclip=false,esp=false,aim=false,farm=false}
local rarities={}
local bills={}
local ftick=0

-- Warna
local AC=Color3.fromRGB(100,60,255)
local BG=Color3.fromRGB(10,10,18)
local PN=Color3.fromRGB(18,18,30)
local DK=Color3.fromRGB(22,22,38)
local TX=Color3.fromRGB(220,220,255)
local SB=Color3.fromRGB(150,150,200)
local ON=Color3.fromRGB(70,200,90)
local OF=Color3.fromRGB(55,55,80)
local RD=Color3.fromRGB(200,50,50)
local WH=Color3.new(1,1,1)

local function C(o,r)
	local u=Instance.new("UICorner") u.CornerRadius=UDim.new(0,r or 7) u.Parent=o
end
local function SK(o,c,t)
	local s=Instance.new("UIStroke") s.Color=c or AC s.Thickness=t or 2 s.Parent=o
end
local function L(p,t,s,c,f,xa)
	local l=Instance.new("TextLabel")
	l.BackgroundTransparency=1 l.Text=t or "" l.TextSize=s or 12
	l.TextColor3=c or TX l.Font=f or Enum.Font.Gotham
	l.TextXAlignment=xa or Enum.TextXAlignment.Center l.Parent=p
	return l
end
-- Ukuran item dalam scroll: lebar 310
local W=310
local function SEP(p,t)
	local l=L(p,"  "..t,10,Color3.fromRGB(200,180,255),Enum.Font.GothamBold,Enum.TextXAlignment.Left)
	l.Size=UDim2.new(0,W,0,20) l.BackgroundColor3=AC l.BackgroundTransparency=0.65
	C(l,5)
end
local function TOG(p,t,k)
	local f=Instance.new("Frame")
	f.Size=UDim2.new(0,W,0,34) f.BackgroundColor3=PN f.BorderSizePixel=0 f.Parent=p C(f)
	local l=L(f,t,11,TX,Enum.Font.Gotham,Enum.TextXAlignment.Left)
	l.Size=UDim2.new(1,-58,1,0) l.Position=UDim2.new(0,10,0,0)
	local b=Instance.new("TextButton")
	b.Size=UDim2.new(0,44,0,22) b.Position=UDim2.new(1,-50,0.5,-11)
	b.BackgroundColor3=OF b.BorderSizePixel=0
	b.Text="OFF" b.TextColor3=WH b.TextSize=10 b.Font=Enum.Font.GothamBold
	b.Parent=f C(b,11)
	b.MouseButton1Click:Connect(function()
		ST[k]=not ST[k]
		b.Text=ST[k] and "ON" or "OFF"
		b.BackgroundColor3=ST[k] and ON or OF
	end)
end
local function BTN(p,t,cb)
	local b=Instance.new("TextButton")
	b.Size=UDim2.new(0,W,0,32) b.BackgroundColor3=AC b.BorderSizePixel=0
	b.Text=t b.TextColor3=WH b.TextSize=11 b.Font=Enum.Font.GothamBold
	b.Parent=p C(b)
	b.MouseButton1Click:Connect(function() if cb then cb() end end)
end
local function PAGE()
	local s=Instance.new("ScrollingFrame")
	s.Size=UDim2.new(1,0,1,0) s.BackgroundTransparency=1 s.BorderSizePixel=0
	s.ScrollBarThickness=3 s.ScrollBarImageColor3=AC
	s.CanvasSize=UDim2.new(0,0,0,0) s.AutomaticCanvasSize=Enum.AutomaticSize.Y
	s.Visible=false
	local ly=Instance.new("UIListLayout")
	ly.Padding=UDim.new(0,5) ly.HorizontalAlignment=Enum.HorizontalAlignment.Center ly.Parent=s
	local pd=Instance.new("UIPadding")
	pd.PaddingTop=UDim.new(0,6) pd.PaddingBottom=UDim.new(0,6) pd.Parent=s
	return s
end

-- ===== MAIN FRAME =====
-- Ukuran mobile: 340 x 380
local MF=Instance.new("Frame")
MF.Name="MF" MF.Size=UDim2.new(0,340,0,380)
MF.Position=UDim2.new(0.5,-170,0.5,-190)
MF.BackgroundColor3=BG MF.BorderSizePixel=0 MF.Visible=false MF.Parent=SG
C(MF,10) SK(MF,AC)

-- Drag
local dg,ds,dp=false
MF.InputBegan:Connect(function(i)
	if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then
		dg=true ds=i.Position dp=MF.Position
	end
end)
MF.InputEnded:Connect(function(i)
	if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then dg=false end
end)
UIS.InputChanged:Connect(function(i)
	if dg and (i.UserInputType==Enum.UserInputType.MouseMove or i.UserInputType==Enum.UserInputType.Touch) then
		local d=i.Position-ds
		MF.Position=UDim2.new(dp.X.Scale,dp.X.Offset+d.X,dp.Y.Scale,dp.Y.Offset+d.Y)
	end
end)

-- Title
local TB=Instance.new("Frame")
TB.Size=UDim2.new(1,0,0,36) TB.BackgroundColor3=AC TB.BorderSizePixel=0 TB.Parent=MF C(TB,8)
local TL=L(TB,"KINGHUB v2  |  Brainrot",13,WH,Enum.Font.GothamBold)
TL.Size=UDim2.new(1,-40,1,0) TL.Position=UDim2.new(0,8,0,0) TL.TextXAlignment=Enum.TextXAlignment.Left
local XB=Instance.new("TextButton")
XB.Size=UDim2.new(0,26,0,26) XB.Position=UDim2.new(1,-32,0.5,-13)
XB.BackgroundColor3=RD XB.BorderSizePixel=0
XB.Text="X" XB.TextColor3=WH XB.TextSize=12 XB.Font=Enum.Font.GothamBold
XB.Parent=TB C(XB,6)
XB.MouseButton1Click:Connect(function() MF.Visible=false end)

-- Tabs: 4 tab dalam 1 baris
local tN={"Player","Farm","ESP","Misc"}
local tB={} local tP={}
local tabRow=Instance.new("Frame")
tabRow.Size=UDim2.new(1,-8,0,28) tabRow.Position=UDim2.new(0,4,0,40)
tabRow.BackgroundTransparency=1 tabRow.Parent=MF
local tLy=Instance.new("UIListLayout")
tLy.FillDirection=Enum.FillDirection.Horizontal tLy.Padding=UDim.new(0,3) tLy.Parent=tabRow

local CA2=Instance.new("Frame")
CA2.Size=UDim2.new(1,-8,1,-74) CA2.Position=UDim2.new(0,4,0,72)
CA2.BackgroundTransparency=1 CA2.Parent=MF

for i,name in ipairs(tN) do
	local b=Instance.new("TextButton")
	b.Size=UDim2.new(0,78,0,26) b.BackgroundColor3=DK b.BorderSizePixel=0
	b.Text=name b.TextColor3=SB b.TextSize=11 b.Font=Enum.Font.GothamBold
	b.Parent=tabRow C(b,6) tB[i]=b
	local pg=PAGE() pg.Parent=CA2 tP[i]=pg
	b.MouseButton1Click:Connect(function()
		for j=1,#tP do
			tP[j].Visible=false tB[j].BackgroundColor3=DK tB[j].TextColor3=SB
		end
		pg.Visible=true b.BackgroundColor3=AC b.TextColor3=WH
	end)
end
tP[1].Visible=true tB[1].BackgroundColor3=AC tB[1].TextColor3=WH

-- ===== TAB 1: PLAYER =====
local T1=tP[1]
SEP(T1,"Speed")
-- Speed row
local SR=Instance.new("Frame")
SR.Size=UDim2.new(0,W,0,38) SR.BackgroundColor3=PN SR.BorderSizePixel=0 SR.Parent=T1 C(SR)
local SL=L(SR,"Speed",11,TX,Enum.Font.Gotham,Enum.TextXAlignment.Left)
SL.Size=UDim2.new(0,55,1,0) SL.Position=UDim2.new(0,8,0,0)
local SBX=Instance.new("TextBox")
SBX.Size=UDim2.new(0,90,0,24) SBX.Position=UDim2.new(0,65,0.5,-12)
SBX.BackgroundColor3=DK SBX.BorderSizePixel=0
SBX.Text="16" SBX.PlaceholderText="angka..."
SBX.TextColor3=WH SBX.TextSize=11 SBX.Font=Enum.Font.Gotham
SBX.Parent=SR C(SBX,5)
local SBTN=Instance.new("TextButton")
SBTN.Size=UDim2.new(0,85,0,24) SBTN.Position=UDim2.new(0,160,0.5,-12)
SBTN.BackgroundColor3=AC SBTN.BorderSizePixel=0
SBTN.Text="Set Speed" SBTN.TextColor3=WH SBTN.TextSize=11 SBTN.Font=Enum.Font.GothamBold
SBTN.Parent=SR C(SBTN,5)
SBTN.MouseButton1Click:Connect(function()
	local v=tonumber(SBX.Text)
	if v and Char and Char:FindFirstChild("Humanoid") then Char.Humanoid.WalkSpeed=v end
end)
SEP(T1,"Movement")
TOG(T1,"Infinite Jump","jump")
TOG(T1,"Noclip (Wall Only)","noclip")
SEP(T1,"God Mode")
TOG(T1,"GODMODE - Anti Tsunami","god")
BTN(T1,"Teleport ke Spawn",function()
	if Char and Char:FindFirstChild("HumanoidRootPart") then
		local sp=workspace:FindFirstChild("SpawnLocation") or workspace:FindFirstChild("Spawn")
		if sp then Char.HumanoidRootPart.CFrame=sp.CFrame+Vector3.new(0,6,0) end
	end
end)
BTN(T1,"Reset Speed",function()
	if Char and Char:FindFirstChild("Humanoid") then Char.Humanoid.WalkSpeed=16 end
end)

-- ===== TAB 2: FARM =====
local T2=tP[2]
SEP(T2,"Pilih Rarity")
local rList={
	{n="Common",c=Color3.fromRGB(180,180,180)},
	{n="Uncommon",c=Color3.fromRGB(100,200,100)},
	{n="Rare",c=Color3.fromRGB(80,120,255)},
	{n="Epic",c=Color3.fromRGB(160,60,220)},
	{n="Legendary",c=Color3.fromRGB(255,160,30)},
	{n="Mythical",c=Color3.fromRGB(255,60,60)},
	{n="Celestial",c=Color3.fromRGB(100,220,255)},
	{n="Divine",c=Color3.fromRGB(255,215,0)},
	{n="Infinity",c=Color3.fromRGB(255,255,255)},
}
for _,r in ipairs(rList) do
	local row=Instance.new("Frame")
	row.Size=UDim2.new(0,W,0,32) row.BackgroundColor3=PN row.BorderSizePixel=0 row.Parent=T2 C(row)
	local dot=Instance.new("Frame")
	dot.Size=UDim2.new(0,8,0,8) dot.Position=UDim2.new(0,10,0.5,-4)
	dot.BackgroundColor3=r.c dot.BorderSizePixel=0 dot.Parent=row C(dot,8)
	local rl=L(row,r.n,11,r.c,Enum.Font.GothamBold,Enum.TextXAlignment.Left)
	rl.Size=UDim2.new(1,-70,1,0) rl.Position=UDim2.new(0,25,0,0)
	local chk=Instance.new("TextButton")
	chk.Size=UDim2.new(0,44,0,22) chk.Position=UDim2.new(1,-50,0.5,-11)
	chk.BackgroundColor3=OF chk.BorderSizePixel=0
	chk.Text="OFF" chk.TextColor3=WH chk.TextSize=10 chk.Font=Enum.Font.GothamBold
	chk.Parent=row C(chk,11)
	local sel=false
	local rName=r.n:lower()
	chk.MouseButton1Click:Connect(function()
		sel=not sel
		rarities[rName]=sel
		chk.Text=sel and "ON" or "OFF"
		chk.BackgroundColor3=sel and ON or OF
	end)
end
SEP(T2,"Auto Farm")
TOG(T2,"Auto Farm","farm")
SEP(T2,"VIP")
BTN(T2,"Buka Tempat VIP",function()
	for _,obj in pairs(workspace:GetDescendants()) do
		local nm=obj.Name:lower()
		if nm:find("vip") or nm:find("door") or nm:find("gate") then
			if obj:IsA("BasePart") then obj.CanCollide=false obj.Transparency=0.9 end
			local pp=obj:FindFirstChildOfClass("ProximityPrompt")
			if pp then pcall(fireproximityprompt,pp) end
		end
	end
end)
BTN(T2,"Take Semua ProximityPrompt",function()
	for _,obj in pairs(workspace:GetDescendants()) do
		local pp=obj:FindFirstChildOfClass("ProximityPrompt")
		if pp then pcall(fireproximityprompt,pp) end
	end
end)

-- ===== TAB 3: ESP =====
local T3=tP[3]
SEP(T3,"Player List")
local pScr=Instance.new("ScrollingFrame")
pScr.Size=UDim2.new(0,W,0,150) pScr.BackgroundColor3=Color3.fromRGB(14,14,24)
pScr.BorderSizePixel=0 pScr.ScrollBarThickness=3 pScr.ScrollBarImageColor3=AC
pScr.CanvasSize=UDim2.new(0,0,0,0) pScr.AutomaticCanvasSize=Enum.AutomaticSize.Y
pScr.Parent=T3 C(pScr)
local pLy=Instance.new("UIListLayout")
pLy.Padding=UDim.new(0,3) pLy.HorizontalAlignment=Enum.HorizontalAlignment.Center pLy.Parent=pScr
local pPd=Instance.new("UIPadding")
pPd.PaddingTop=UDim.new(0,4) pPd.PaddingBottom=UDim.new(0,4) pPd.Parent=pScr

local function REF()
	for _,c in pairs(pScr:GetChildren()) do
		if not c:IsA("UIListLayout") and not c:IsA("UIPadding") then c:Destroy() end
	end
	local found=false
	for _,plr in pairs(P:GetPlayers()) do
		if plr~=LP then
			found=true
			local row=Instance.new("Frame")
			row.Size=UDim2.new(0,W-10,0,30) row.BackgroundColor3=DK row.BorderSizePixel=0 row.Parent=pScr C(row,6)
			local nl=L(row,plr.Name,11,TX,Enum.Font.Gotham,Enum.TextXAlignment.Left)
			nl.Size=UDim2.new(1,-80,1,0) nl.Position=UDim2.new(0,8,0,0)
			local tb=Instance.new("TextButton")
			tb.Size=UDim2.new(0,68,0,22) tb.Position=UDim2.new(1,-74,0.5,-11)
			tb.BackgroundColor3=AC tb.BorderSizePixel=0
			tb.Text="TP To" tb.TextColor3=WH tb.TextSize=11 tb.Font=Enum.Font.GothamBold
			tb.Parent=row C(tb,5)
			local tgt=plr
			tb.MouseButton1Click:Connect(function()
				if tgt.Character and tgt.Character:FindFirstChild("HumanoidRootPart") and Char and Char:FindFirstChild("HumanoidRootPart") then
					Char.HumanoidRootPart.CFrame=tgt.Character.HumanoidRootPart.CFrame+Vector3.new(2,0,2)
				end
			end)
		end
	end
	if not found then
		local el=L(pScr,"Tidak ada player lain",11,SB)
		el.Size=UDim2.new(0,W-10,0,28)
	end
end
REF()
P.PlayerAdded:Connect(REF)
P.PlayerRemoving:Connect(function() task.wait(0.1) REF() end)
BTN(T3,"Refresh",REF)
SEP(T3,"ESP & Aim")
TOG(T3,"ESP Player","esp")
TOG(T3,"Aimlock (Tahan Klik Kanan)","aim")

-- ===== TAB 4: MISC =====
local T4=tP[4]
SEP(T4,"Utilities")
BTN(T4,"Respawn",function() LP:LoadCharacter() end)
BTN(T4,"Copy UserID",function() pcall(function() setclipboard(tostring(LP.UserId)) end) end)
BTN(T4,"Fullbright",function()
	local Lg=game:GetService("Lighting")
	Lg.Brightness=10 Lg.ClockTime=14 Lg.GlobalShadows=false Lg.Ambient=Color3.fromRGB(255,255,255)
end)
BTN(T4,"Reset Lighting",function()
	local Lg=game:GetService("Lighting")
	Lg.Brightness=2 Lg.ClockTime=14 Lg.GlobalShadows=true Lg.Ambient=Color3.fromRGB(70,70,70)
end)

-- ===== OPEN BUTTON =====
local OB=Instance.new("TextButton")
OB.Size=UDim2.new(0,110,0,28) OB.Position=UDim2.new(0,8,0,8)
OB.BackgroundColor3=AC OB.BorderSizePixel=0
OB.Text="KINGHUB v2" OB.TextColor3=WH OB.TextSize=12 OB.Font=Enum.Font.GothamBold
OB.Visible=false OB.Parent=SG C(OB) SK(OB,Color3.fromRGB(150,100,255),1)
OB.MouseButton1Click:Connect(function() MF.Visible=not MF.Visible end)

-- ===== KEY FRAME =====
-- Ukuran mobile kecil: 320 x 200
local KF=Instance.new("Frame")
KF.Name="KF" KF.Size=UDim2.new(0,320,0,200)
KF.Position=UDim2.new(0.5,-160,0.5,-100)
KF.BackgroundColor3=BG KF.BorderSizePixel=0 KF.Visible=true KF.Parent=SG
C(KF,10) SK(KF,AC)

local kTop=Instance.new("Frame")
kTop.Size=UDim2.new(1,0,0,40) kTop.BackgroundColor3=AC kTop.BorderSizePixel=0 kTop.Parent=KF C(kTop,8)
local kTL=L(kTop,"KINGHUB v2  |  Key System",14,WH,Enum.Font.GothamBold)
kTL.Size=UDim2.new(1,0,1,0)

local kSub=L(KF,"Masukkan key untuk lanjut",11,SB)
kSub.Size=UDim2.new(1,0,0,22) kSub.Position=UDim2.new(0,0,0,46)

local kBox=Instance.new("TextBox")
kBox.Size=UDim2.new(0,280,0,32) kBox.Position=UDim2.new(0.5,-140,0,74)
kBox.BackgroundColor3=DK kBox.BorderSizePixel=0
kBox.Text="" kBox.PlaceholderText="Masukkan Key..."
kBox.TextColor3=WH kBox.PlaceholderColor3=SB kBox.TextSize=12
kBox.Font=Enum.Font.Gotham kBox.ClearTextOnFocus=false
kBox.Parent=KF C(kBox)

local gBtn=Instance.new("TextButton")
gBtn.Size=UDim2.new(0,130,0,30) gBtn.Position=UDim2.new(0.5,-138,0,114)
gBtn.BackgroundColor3=Color3.fromRGB(40,40,65) gBtn.BorderSizePixel=0
gBtn.Text="Get Key" gBtn.TextColor3=TX gBtn.TextSize=12 gBtn.Font=Enum.Font.GothamBold
gBtn.Parent=KF C(gBtn)

local cBtn=Instance.new("TextButton")
cBtn.Size=UDim2.new(0,130,0,30) cBtn.Position=UDim2.new(0.5,8,0,114)
cBtn.BackgroundColor3=AC cBtn.BorderSizePixel=0
cBtn.Text="Confirm Key" cBtn.TextColor3=WH cBtn.TextSize=12 cBtn.Font=Enum.Font.GothamBold
cBtn.Parent=KF C(cBtn)

local kStat=L(KF,"",11,RD)
kStat.Size=UDim2.new(1,0,0,16) kStat.Position=UDim2.new(0,0,1,-20)

gBtn.MouseButton1Click:Connect(function()
	pcall(function() setclipboard(KEY) end)
	kStat.TextColor3=ON kStat.Text="Disalin! Paste lalu Confirm."
end)

cBtn.MouseButton1Click:Connect(function()
	if kBox.Text:gsub("%s","")== KEY then
		verified=true
		KF.Visible=false
		MF.Visible=true
		OB.Visible=true
	else
		kStat.TextColor3=RD kStat.Text="Key Salah!"
		kBox.Text=""
		local op=KF.Position
		for i=1,6 do
			task.wait(0.04)
			KF.Position=op+UDim2.new(0,i%2==0 and 6 or -6,0,0)
		end
		KF.Position=op
	end
end)

UIS.InputBegan:Connect(function(i,gpe)
	if gpe then return end
	if i.KeyCode==Enum.KeyCode.RightControl and verified then
		MF.Visible=not MF.Visible
	end
end)

UIS.JumpRequest:Connect(function()
	if ST.jump and Char and Char:FindFirstChild("Humanoid") then
		Char.Humanoid:ChangeState(Enum.HumanoidStateType.Jumping)
	end
end)

RS.Heartbeat:Connect(function(dt)
	if ST.god and Char then
		local h=Char:FindFirstChildOfClass("Humanoid")
		if h then h.Health=h.MaxHealth end
	end
	if ST.noclip and Char then
		for _,pt in pairs(Char:GetChildren()) do
			if pt:IsA("BasePart") then pt.CanCollide=false end
		end
	end
	-- Translate Indonesia ke English rarity
	local translate={
		["umum"]="common",["biasa"]="common",
		["tidak umum"]="uncommon",["langka"]="rare",
		["epik"]="epic",["legendaris"]="legendary",
		["mitos"]="mythical",["ilahi"]="celestial",
		["surgawi"]="celestial",["ketuhanan"]="divine",
		["ilahiah"]="divine",["tak terbatas"]="infinity",
		["abadi"]="infinity",
	}
	local function matchRar(txt)
		if not txt then return false end
		local t=txt:lower()
		for rar,en in pairs(rarities) do
			if en and t:find(rar) then return true end
		end
		for indo,eng in pairs(translate) do
			if t:find(indo) and rarities[eng] then return true end
		end
		return false
	end
	ftick=ftick+dt
	if ST.farm and ftick>=0.5 then
		ftick=0
		if Char and Char:FindFirstChild("HumanoidRootPart") then
			for _,obj in pairs(workspace:GetDescendants()) do
				local matched=false
				local targetPart=nil
				-- Scan BillboardGui/SurfaceGui (title brainrot)
				if obj:IsA("BillboardGui") or obj:IsA("SurfaceGui") then
					for _,ch in pairs(obj:GetDescendants()) do
						if ch:IsA("TextLabel") and matchRar(ch.Text) then
							matched=true
							if obj.Parent and obj.Parent:IsA("BasePart") then
								targetPart=obj.Parent
							elseif obj.Adornee and obj.Adornee:IsA("BasePart") then
								targetPart=obj.Adornee
							end
							break
						end
					end
				end
				-- Fallback: cek nama Part/Model
				if not matched and obj:IsA("BasePart") then
					if matchRar(obj.Name) then
						matched=true targetPart=obj
					end
				end
				if matched and targetPart then
					local dist=(Char.HumanoidRootPart.Position-targetPart.Position).Magnitude
					if dist<600 then
						Char.HumanoidRootPart.CFrame=CFrame.new(targetPart.Position+Vector3.new(0,5,0))
						local mdl=targetPart.Parent
						if mdl then
							for _,d in pairs(mdl:GetDescendants()) do
								local pp=d:FindFirstChildOfClass("ProximityPrompt")
								if pp then pcall(fireproximityprompt,pp) end
							end
							local pp2=mdl:FindFirstChildOfClass("ProximityPrompt")
							if pp2 then pcall(fireproximityprompt,pp2) end
						end
						local pp3=targetPart:FindFirstChildOfClass("ProximityPrompt")
						if pp3 then pcall(fireproximityprompt,pp3) end
					end
				end
			end
		end
	end
end)

RS.RenderStepped:Connect(function()
	if ST.esp then
		for _,plr in pairs(P:GetPlayers()) do
			if plr~=LP and plr.Character then
				local root=plr.Character:FindFirstChild("HumanoidRootPart")
				if root and not bills[plr.Name] then
					local bg=Instance.new("BillboardGui")
					bg.Size=UDim2.new(0,100,0,32) bg.StudsOffset=Vector3.new(0,3,0) bg.AlwaysOnTop=true bg.Parent=root
					local l2=Instance.new("TextLabel")
					l2.Size=UDim2.new(1,0,1,0) l2.BackgroundTransparency=1
					l2.Text=plr.Name l2.TextColor3=Color3.fromRGB(255,80,80)
					l2.TextStrokeTransparency=0 l2.TextSize=13 l2.Font=Enum.Font.GothamBold l2.Parent=bg
					bills[plr.Name]=bg
				end
			end
		end
	else
		for k,b in pairs(bills) do
			if b and b.Parent then b:Destroy() end
			bills[k]=nil
		end
	end
	if ST.aim and UIS:IsMouseButtonPressed(Enum.UserInputType.MouseButton2) then
		local best=nil local bd=math.huge
		for _,plr in pairs(P:GetPlayers()) do
			if plr~=LP and plr.Character then
				local head=plr.Character:FindFirstChild("Head")
				if head then
					local sp,on=Cam:WorldToScreenPoint(head.Position)
					if on then
						local mid=Vector2.new(Cam.ViewportSize.X/2,Cam.ViewportSize.Y/2)
						local d=(Vector2.new(sp.X,sp.Y)-mid).Magnitude
						if d<bd then bd=d best=head end
					end
				end
			end
		end
		if best then Cam.CFrame=CFrame.new(Cam.CFrame.Position,best.Position) end
	end
end)

print("[KINGHUB v2] Key: KINGHUB-V2-2025")
