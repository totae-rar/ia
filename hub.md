local Players=game:GetService("Players")
local RunService=game:GetService("RunService")
local UIS=game:GetService("UserInputService")
local TweenService=game:GetService("TweenService")
local LP=Players.LocalPlayer
local Cam=workspace.CurrentCamera
local Mouse=LP:GetMouse()
local gui=Instance.new("ScreenGui",LP:WaitForChild("PlayerGui"))
gui.Name="ToTAE_IA_GUI"
gui.ResetOnSpawn=false
gui.DisplayOrder=1000000
gui.IgnoreGuiInset=true
gui.ZIndexBehavior=Enum.ZIndexBehavior.Global
local ESP_ENABLED=false
local AIMBOT_ENABLED=false
local TELEPORT_ENABLED=false
local TELEPORT_KEY=Enum.KeyCode.T
local ESP_COLOR=Color3.fromRGB(255,0,0)
local aiming=false
local closed=false
local esp={}
local function tween(o,t,p)
    TweenService:Create(o,TweenInfo.new(t,Enum.EasingStyle.Quad,Enum.EasingDirection.Out),p):Play()
end
local function newESP(char)
    local h=Instance.new("Highlight")
    h.FillColor=ESP_COLOR
    h.OutlineColor=Color3.new(1,1,1)
    h.FillTransparency=0.5
    h.DepthMode=Enum.HighlightDepthMode.AlwaysOnTop
    h.Adornee=char
    h.Parent=workspace
    return h
end
RunService.RenderStepped:Connect(function()
    if closed then return end
    for _,p in ipairs(Players:GetPlayers())do
        if p~=LP then
            local c=p.Character
            local hum=c and c:FindFirstChildOfClass("Humanoid")
            if ESP_ENABLED and c and hum and hum.Health>0 then
                if not esp[c] then esp[c]=newESP(c) end
                esp[c].FillColor=ESP_COLOR
            elseif esp[c] then
                esp[c]:Destroy()
                esp[c]=nil
            end
        end
    end
end)
local function getNearest()
    local best=nil
    local dist=math.huge
    for _,p in ipairs(Players:GetPlayers())do
        if p~=LP then
            local c=p.Character
            local h=c and c:FindFirstChild("Head")
            local hum=c and c:FindFirstChildOfClass("Humanoid")
            if h and hum and hum.Health>0 then
                local d=(Cam.CFrame.Position-h.Position).Magnitude
                if d<dist then dist=d best=h end
            end
        end
    end
    return best
end
RunService.RenderStepped:Connect(function()
    if closed then return end
    if AIMBOT_ENABLED and aiming then
        local h=getNearest()
        if h then
            Cam.CFrame=Cam.CFrame:Lerp(CFrame.new(Cam.CFrame.Position,h.Position),0.15)
        end
    end
end)
UIS.InputBegan:Connect(function(i,g)
    if g or closed then return end
    if i.KeyCode==Enum.KeyCode.J and AIMBOT_ENABLED then
        aiming=not aiming
    end
    if i.KeyCode==TELEPORT_KEY and TELEPORT_ENABLED then
        local char=LP.Character
        local hrp=char and char:FindFirstChild("HumanoidRootPart")
        if not hrp then return end
        local mousePos=Mouse.Hit.Position
        local rayOrigin=Vector3.new(mousePos.X,mousePos.Y+5,mousePos.Z)
        local rayDirection=Vector3.new(0,-10,0)
        local rayParams=RaycastParams.new()
        rayParams.FilterDescendantsInstances={char}
        rayParams.FilterType=Enum.RaycastFilterType.Blacklist
        local rayResult=workspace:Raycast(rayOrigin,rayDirection,rayParams)
        if rayResult and rayResult.Position then
            hrp.CFrame=CFrame.new(rayResult.Position + Vector3.new(0,3,0))
        else
            -- No ground detected, do not teleport
        end
    end
end)
local small=Instance.new("Frame",gui)
small.Size=UDim2.fromScale(0.26,0.22)
small.Position=UDim2.fromScale(0.37,0.36)
small.BackgroundColor3=Color3.fromRGB(20,20,25)
small.Active=true
small.Draggable=true
Instance.new("UICorner",small).CornerRadius=UDim.new(0,18)
Instance.new("UIStroke",small).Color=Color3.fromRGB(60,60,70)
local title=Instance.new("TextLabel",small)
title.Size=UDim2.fromScale(1,0.35)
title.BackgroundTransparency=1
title.Text="ToTAE IA"
title.Font=Enum.Font.GothamBold
title.TextScaled=true
title.TextColor3=Color3.fromRGB(235,235,235)
local run=Instance.new("TextButton",small)
run.Size=UDim2.fromScale(0.75,0.25)
run.Position=UDim2.fromScale(0.125,0.55)
run.Text="Run"
run.Font=Enum.Font.GothamBold
run.TextScaled=true
run.TextColor3=Color3.new(1,1,1)
run.BackgroundColor3=Color3.fromRGB(0,170,120)
Instance.new("UICorner",run).CornerRadius=UDim.new(1,0)
local big=Instance.new("Frame",gui)
big.Size=UDim2.fromScale(0.55,0.55)
big.Position=UDim2.fromScale(0.225,0.225)
big.BackgroundColor3=Color3.fromRGB(20,20,25)
big.BackgroundTransparency=1
big.Visible=false
big.Active=true
big.Draggable=true
Instance.new("UICorner",big).CornerRadius=UDim.new(0,22)
local bStroke=Instance.new("UIStroke",big)
bStroke.Color=Color3.fromRGB(60,60,70)
bStroke.Transparency=1
local topBar=Instance.new("Frame",big)
topBar.Size=UDim2.fromScale(1,0.12)
topBar.BackgroundTransparency=1
local minimize=Instance.new("TextButton",topBar)
minimize.Size=UDim2.fromScale(0.06,0.7)
minimize.Position=UDim2.fromScale(0.88,0.15)
minimize.Text="-"
minimize.Font=Enum.Font.GothamBold
minimize.TextScaled=true
minimize.BackgroundTransparency=1
minimize.TextColor3=Color3.new(1,1,1)
local close=Instance.new("TextButton",topBar)
close.Size=UDim2.fromScale(0.06,0.7)
close.Position=UDim2.fromScale(0.94,0.15)
close.Text="X"
close.Font=Enum.Font.GothamBold
close.TextScaled=true
close.BackgroundTransparency=1
close.TextColor3=Color3.fromRGB(255,80,80)
local restore=Instance.new("TextButton",gui)
restore.Size=UDim2.fromScale(0.05,0.08)
restore.Position=UDim2.fromScale(0.02,0.85)
restore.Visible=false
restore.Text="ToTAE"
restore.Font=Enum.Font.GothamBold
restore.TextScaled=true
restore.BackgroundColor3=Color3.fromRGB(20,20,25)
restore.TextColor3=Color3.new(1,1,1)
Instance.new("UICorner",restore)
minimize.MouseButton1Click:Connect(function()
    big.Visible=false
    restore.Visible=true
end)
restore.MouseButton1Click:Connect(function()
    big.Visible=true
    restore.Visible=false
end)
close.MouseButton1Click:Connect(function()
    closed=true
    for _,h in pairs(esp)do h:Destroy()end
    gui:Destroy()
end)
local welcome=Instance.new("TextLabel",big)
welcome.Size=UDim2.fromScale(1,0.12)
welcome.BackgroundTransparency=1
welcome.Text="Welcome, "..LP.DisplayName
welcome.Font=Enum.Font.GothamBold
welcome.TextScaled=true
welcome.TextColor3=Color3.fromRGB(235,235,235)
welcome.TextTransparency=1
local side=Instance.new("Frame",big)
side.Size=UDim2.fromScale(0.22,0.88)
side.Position=UDim2.fromScale(0,0.12)
side.BackgroundColor3=Color3.fromRGB(25,25,30)
Instance.new("UICorner",side).CornerRadius=UDim.new(0,18)
local sideLayout=Instance.new("UIListLayout",side)
sideLayout.Padding=UDim.new(0,10)
sideLayout.HorizontalAlignment=Enum.HorizontalAlignment.Center
local function tab(text)
    local b=Instance.new("TextButton",side)
    b.Size=UDim2.fromScale(0.85,0.12)
    b.Text=text
    b.Font=Enum.Font.GothamBold
    b.TextScaled=true
    b.TextColor3=Color3.new(1,1,1)
    b.BackgroundColor3=Color3.fromRGB(45,45,55)
    Instance.new("UICorner",b)
    b.AutoButtonColor=false
    b.MouseEnter:Connect(function()tween(b,0.2,{BackgroundColor3=Color3.fromRGB(60,60,70)})end)
    b.MouseLeave:Connect(function()tween(b,0.2,{BackgroundColor3=Color3.fromRGB(45,45,55)})end)
    return b
end
local mainBtn=tab("Main")
local creditsBtn=tab("Credits")
local content=Instance.new("Frame",big)
content.Size=UDim2.fromScale(0.78,0.88)
content.Position=UDim2.fromScale(0.22,0.12)
content.BackgroundTransparency=1
local main=Instance.new("Frame",content)
main.Size=UDim2.fromScale(1,1)
main.BackgroundTransparency=1
local layout=Instance.new("UIListLayout",main)
layout.Padding=UDim.new(0,12)
local function createToggle(text,callback)
    local container=Instance.new("Frame",main)
    container.Size=UDim2.new(0.9,0,0,50)
    container.BackgroundTransparency=1
    local label=Instance.new("TextLabel",container)
    label.Size=UDim2.new(0.7,0,1,0)
    label.Position=UDim2.new(0,0,0,0)
    label.BackgroundTransparency=1
    label.Font=Enum.Font.GothamBold
    label.Text=text
    label.TextColor3=Color3.new(1,1,1)
    label.TextScaled=true
    label.TextXAlignment=Enum.TextXAlignment.Left
    local switchBg=Instance.new("Frame",container)
    switchBg.Size=UDim2.new(0,50,0,25)
    switchBg.Position=UDim2.new(1,-50,0.5,-12)
    switchBg.BackgroundColor3=Color3.fromRGB(70,70,90)
    switchBg.ClipsDescendants=true
    Instance.new("UICorner",switchBg).CornerRadius=UDim.new(0,12)
    local switchCircle=Instance.new("Frame",switchBg)
    switchCircle.Size=UDim2.new(0,22,0,22)
    switchCircle.Position=UDim2.new(0,2,0,1.5)
    switchCircle.BackgroundColor3=Color3.fromRGB(255,255,255)
    Instance.new("UICorner",switchCircle).CornerRadius=UDim.new(1,0)
    local state=false
    local function updateVisual()
        if state then
            tween(switchBg,0.2,{BackgroundColor3=Color3.fromRGB(80,130,80)})
            tween(switchCircle,0.2,{Position=UDim2.new(1,-24,0,1.5)})
        else
            tween(switchBg,0.2,{BackgroundColor3=Color3.fromRGB(70,70,90)})
            tween(switchCircle,0.2,{Position=UDim2.new(0,2,0,1.5)})
        end
    end
    switchBg.InputBegan:Connect(function(input)
        if input.UserInputType==Enum.UserInputType.MouseButton1 then
            state=not state
            updateVisual()
            callback(state)
        end
    end)
    label.InputBegan:Connect(function(input)
        if input.UserInputType==Enum.UserInputType.MouseButton1 then
            state=not state
            updateVisual()
            callback(state)
        end
    end)
    updateVisual()
    return container
end
for _,v in pairs(main:GetChildren())do if v:IsA("Frame")then v:Destroy()end end
local espToggle=createToggle("ESP",function(v)ESP_ENABLED=v end)
local colorRow=Instance.new("Frame",main)
colorRow.Size=UDim2.new(0.9,0,0,35)
colorRow.BackgroundTransparency=1
local row=Instance.new("UIListLayout",colorRow)
row.FillDirection=Enum.FillDirection.Horizontal
row.Padding=UDim.new(0,8)
row.HorizontalAlignment=Enum.HorizontalAlignment.Center
colorRow.LayoutOrder=2
local colors={{Name="Red",Color=Color3.fromRGB(255,0,0)},{Name="Blue",Color=Color3.fromRGB(0,170,255)},{Name="Green",Color=Color3.fromRGB(0,255,120)},{Name="White",Color=Color3.fromRGB(255,255,255)}}
for _,v in ipairs(colors)do
    local b=Instance.new("TextButton",colorRow)
    b.Size=UDim2.new(0,70,1,0)
    b.Text=v.Name
    b.Font=Enum.Font.GothamBold
    b.TextScaled=true
    b.TextColor3=Color3.new(1,1,1)
    b.BackgroundColor3=Color3.fromRGB(40,40,50)
    Instance.new("UICorner",b)
    b.AutoButtonColor=false
    b.MouseEnter:Connect(function()tween(b,0.15,{BackgroundColor3=Color3.fromRGB(55,55,70)})end)
    b.MouseLeave:Connect(function()tween(b,0.15,{BackgroundColor3=Color3.fromRGB(40,40,50)})end)
    b.MouseButton1Click:Connect(function()
        ESP_COLOR=v.Color
    end)
end
colorRow.Parent=main
local aimbotToggle=createToggle("Aimbot (J)",function(v)AIMBOT_ENABLED=v aiming=false end)
local tpToggle=createToggle("Click Key to Teleport",function(v)TELEPORT_ENABLED=v end)
local keyBtn=Instance.new("TextButton",main)
keyBtn.Size=UDim2.new(0.9,0,0,50)
keyBtn.Text="Teleport Key: "..TELEPORT_KEY.Name
keyBtn.Font=Enum.Font.GothamBold
keyBtn.TextScaled=true
keyBtn.TextColor3=Color3.new(1,1,1)
keyBtn.BackgroundColor3=Color3.fromRGB(70,70,90)
Instance.new("UICorner",keyBtn)
keyBtn.AutoButtonColor=false
keyBtn.LayoutOrder=5
keyBtn.MouseEnter:Connect(function()tween(keyBtn,0.15,{BackgroundColor3=Color3.fromRGB(90,90,110)})end)
keyBtn.MouseLeave:Connect(function()tween(keyBtn,0.15,{BackgroundColor3=Color3.fromRGB(70,70,90)})end)
keyBtn.MouseButton1Click:Connect(function()
    keyBtn.Text="Press a key..."
    local conn
    conn=UIS.InputBegan:Connect(function(i)
        if i.UserInputType==Enum.UserInputType.Keyboard and i.KeyCode~=Enum.KeyCode.Unknown then
            TELEPORT_KEY=i.KeyCode
            keyBtn.Text="Teleport Key: "..i.KeyCode.Name
            conn:Disconnect()
        end
    end)
end)
local credits=Instance.new("TextLabel",content)
credits.Size=UDim2.new(1,0,1,0)
credits.BackgroundTransparency=1
credits.Text="Credits: ToTAE_pop\nDC: totaepop"
credits.Font=Enum.Font.Gotham
credits.TextScaled=true
credits.TextColor3=Color3.fromRGB(200,200,200)
credits.Visible=false
mainBtn.MouseButton1Click:Connect(function()
    main.Visible=true
    credits.Visible=false
end)
creditsBtn.MouseButton1Click:Connect(function()
    main.Visible=false
    credits.Visible=true
end)
run.MouseButton1Click:Connect(function()
    tween(small,1,{BackgroundTransparency=1})
    task.delay(1,function()small.Visible=false end)
    task.delay(3,function()
        big.Visible=true
        tween(big,1,{BackgroundTransparency=0.12})
        tween(bStroke,1,{Transparency=0})
        tween(welcome,1,{TextTransparency=0})
    end)
end)

