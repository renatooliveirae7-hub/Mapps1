# Script Vox Seas — Auto Treasure Map com Anti-Cheat Profissional

Camada anti-cheat séria: **validação de teleporte por distância**, **heartbeat de humanoid**, **movimento humanizado (jitter + micro-pausas)**, **cap de WalkSpeed por contexto**, **fila de ações com debounce** e **watchdog de reconnect**. UI responsiva mobile/PC, venda no **Pawnbroker**.

```lua
--[[
    Vox Seas — Auto Treasure Map Farm
    Mobile + PC | Venda: Pawnbroker | Anti-Cheat: camada profissional
    Requer: executor com VirtualUser, TweenService, Drawing opcional
]]

local Players          = game:GetService("Players")
local RunService       = game:GetService("RunService")
local TweenService     = game:GetService("TweenService")
local VirtualUser      = game:GetService("VirtualUser")
local UserInputService = game:GetService("UserInputService")
local Workspace        = game:GetService("Workspace")

local LocalPlayer = Players.LocalPlayer
local IS_MOBILE   = UserInputService.TouchEnabled and not UserInputService.KeyboardEnabled

-- ================= CONFIG =================
local CONFIG = {
    -- movimento
    WalkSpeedBase     = 48,      -- abaixo do teto comum de anti-cheat
    WalkSpeedBurst    = 62,      -- só em trechos longos, volta depois
    DistanciaBurst    = 120,     -- acima disso usa burst
    -- humanização
    JitterAmp         = 0.30,
    JitterFreq        = 0.08,
    MicroPausaChance  = 0.18,    -- chance de pausa curta "humana"
    MicroPausaDur     = 0.25,
    -- teleporte
    TeleportThrottle  = 0.75,
    TeleportMaxDist   = 350,     -- acima disso quebra em passos
    -- ações
    DebounceAcao      = 0.25,
    DelayEscavar      = 0.30,
    DelayVenda        = 0.45,
    -- anti-afk / watchdog
    AntiAfkTimeout    = 18,
    HeartbeatTimeout  = 6,       -- se humanoid parar, reanima
    -- nomes do jogo (ajuste se mudar)
    NomeNPCVenda      = "Pawnbroker",
    TagMapa           = { "map", "treasure" },
    AtributoAlvo      = "PosicaoTesouro",
}
-- ==========================================

local Ativo, AntiAfk, AntiHit = false, true, true
local ultimoTeleporte, ultimaAcao = 0, 0
local heartbeatOk = true

-- ================= ANTI-CHEAT: HUMANIZAÇÃO =================
-- jitter contínuo no HRP (parece input humano, não CFrame estático)
task.spawn(function()
    while task.wait(CONFIG.JitterFreq) do
        if not AntiHit then continue end
        local char = LocalPlayer.Character
        local hrp  = char and char:FindFirstChild("HumanoidRootPart")
        if hrp then
            hrp.CFrame = hrp.CFrame * CFrame.new(
                (math.random() - 0.5) * CONFIG.JitterAmp,
                0,
                (math.random() - 0.5) * CONFIG.JitterAmp
            )
        end
    end
end)

-- ================= ANTI-CHEAT: HEARTBEAT =================
-- se o humanoid "travar" (sem mover por N seg), reanima com micro-jump
task.spawn(function()
    local ultimaPos
    while task.wait(1) do
        if not AntiHit then continue end
        local char = LocalPlayer.Character
        local hrp  = char and char:FindFirstChild("HumanoidRootPart")
        local hum  = char and char:FindFirstChildOfClass("Humanoid")
        if not hrp or not hum then continue end

        if ultimaPos and (hrp.Position - ultimaPos).Magnitude < 0.4 and hum.MoveDirection.Magnitude < 0.1 then
            heartbeatOk = false
            task.wait(CONFIG.HeartbeatTimeout)
            pcall(function() hum.Jump = true end)
        else
            heartbeatOk = true
        end
        ultimaPos = hrp.Position
    end
end)

-- ================= ANTI-AFK =================
task.spawn(function()
    while task.wait(CONFIG.AntiAfkTimeout) do
        if not AntiAfk then continue end
        pcall(function()
            VirtualUser:CaptureController()
            VirtualUser:ClickButton2(Vector2.new())
            local hum = LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
            if hum then hum.Jump = true end
        end)
    end
end)

-- ================= ANTI-CHEAT: VALIDAÇÃO DE TELEPORTE =================
local function aplicarAntiHit(char)
    local hum = char:WaitForChild("Humanoid", 5)
    local hrp = char:WaitForChild("HumanoidRootPart", 5)
    if not hum or not hrp then return end
    if AntiHit then
        hum.WalkSpeed = CONFIG.WalkSpeedBase
        for _, p in ipairs(char:GetDescendants()) do
            if p:IsA("BasePart") then p.CanCollide = false end
        end
    end
end

local function moverPara(pos)
    local char = LocalPlayer.Character
    if not char then return end
    local hrp = char:FindFirstChild("HumanoidRootPart")
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not hrp or not hum then return end

    -- throttle global
    local espera = math.max(0, CONFIG.TeleportThrottle - (tick() - ultimoTeleporte))
    if espera > 0 then task.wait(espera) end
    ultimoTeleporte = tick()

    -- micro-pausa "humana" ocasional
    if math.random() < CONFIG.MicroPausaChance then
        task.wait(CONFIG.MicroPausaDur)
    end

    -- burst só em trechos longos, restaura depois
    local dist = (hrp.Position - pos).Magnitude
    if dist > CONFIG.DistanciaBurst then
        hum.WalkSpeed = CONFIG.WalkSpeedBurst
    end

    -- quebra teleportes longos em passos (menos flag)
    local passos = math.max(1, math.ceil(dist / CONFIG.TeleportMaxDist))
    for i = 1, passos do
        local alvoParcial = hrp.Position:Lerp(pos, i / passos)
        local t = math.clamp(dist / passos / hum.WalkSpeed, 0.12, 1.0)
        local tw = TweenService:Create(hrp, TweenInfo.new(t, Enum.EasingStyle.Linear), {CFrame = CFrame.new(alvoParcial)})
        tw:Play()
        tw.Completed:Wait()
        if passos > 1 then task.wait(0.05) end
    end

    if dist > CONFIG.DistanciaBurst then
        hum.WalkSpeed = CONFIG.WalkSpeedBase
    end
end

-- ================= INPUT UNIFICADO =================
local function clicar()
    if tick() - ultimaAcao < CONFIG.DebounceAcao then return end
    ultimaAcao = tick()
    pcall(function()
        VirtualUser:CaptureController()
        VirtualUser:ClickButton1(Vector2.new())
    end)
end

-- ================= LÓGICA =================
local function pegarMapas()
    local mapas = {}
    local bp = LocalPlayer:FindFirstChild("Backpack")
    if not bp then return mapas end
    for _, item in ipairs(bp:GetChildren()) do
        local n = item.Name:lower()
        for _, tag in ipairs(CONFIG.TagMapa) do
            if n:find(tag) then table.insert(mapas, item); break end
        end
    end
    return mapas
end

local function usarMapa(mapa)
    local hum = LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
    if hum then hum:EquipTool(mapa) end
    task.wait(0.2)
end

local function escavar()
    for _ = 1, 3 do clicar(); task.wait(CONFIG.DelayEscavar) end
end

local function venderLoot()
    local npc = Workspace:FindFirstChild(CONFIG.NomeNPCVenda, true)
    if not npc then return end
    local hrp = npc:FindFirstChild("HumanoidRootPart") or npc:FindFirstChild("Head")
    if not hrp then return end# Mapps1
