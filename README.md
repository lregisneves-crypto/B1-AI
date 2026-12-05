
--========================================================
-- B1 GPT 1.5 | STAR EDITION
-- PAINEL MENOR | SEM GERADOR DE IMAGENS
--========================================================

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local UIS = game:GetService("UserInputService")
local HttpService = game:GetService("HttpService")
local Player = Players.LocalPlayer

local CHAT_MODEL = "gemini-3.1-flash-lite-preview"

local BLUE = Color3.fromRGB(40,135,255)
local DARK = Color3.fromRGB(9,20,42)
local WHITE = Color3.fromRGB(240,246,255)

-- COLOQUE SUA API KEY LOCALMENTE
local API_KEY = ""

-- HTTP
local function httpPost(url, body)
    local req = request or http_request
    if not req and syn then req = syn.request end

    if not req then
        return false, "HTTP nao disponivel."
    end

    local ok, response = pcall(function()
        return req({
            Url = url,
            Method = "POST",
            Headers = {
                ["Content-Type"] = "application/json",
                ["x-goog-api-key"] = API_KEY
            },
            Body = HttpService:JSONEncode(body)
        })
    end)

    if not ok then return false, tostring(response) end

    if response.StatusCode and response.StatusCode >= 400 then
        return false, "Erro HTTP " .. response.StatusCode
    end

    local decoded, data = pcall(function()
        return HttpService:JSONDecode(response.Body)
    end)

    if not decoded then return false, "Resposta invalida." end

    return true, data
end

-- CRIAR INTERFACE
local gui = Instance.new("ScreenGui")
gui.Name = "B1GPT15"
gui.ResetOnSpawn = false
gui.IgnoreGuiInset = true
gui.DisplayOrder = 100
gui.Parent = Player:WaitForChild("PlayerGui")

local function make(class, props, parent)
    local obj = Instance.new(class)

    for k,v in pairs(props or {}) do
        obj[k] = v
    end

    obj.Parent = parent
    return obj
end

local function round(obj, radius)
    make("UICorner", {
        CornerRadius = UDim.new(0,radius)
    },obj)
end

local function outline(obj)
    make("UIStroke", {
        Color = BLUE,
        Thickness = 1.3,
        Transparency = 0.2
    },obj)
end

-- AVATAR
local avatar = ""

pcall(function()
    avatar = Players:GetUserThumbnailAsync(
        Player.UserId,
        Enum.ThumbnailType.HeadShot,
        Enum.ThumbnailSize.Size150x150
    )
end)

local root = make("Frame", {
    Size = UDim2.fromScale(1,1),
    BackgroundTransparency = 1
},gui)

-- BOLINHA
local bubble = make("ImageButton", {
    Size = UDim2.fromOffset(53,53),
    Position = UDim2.new(1,-70,0.55,0),
    BackgroundColor3 = DARK,
    Image = avatar,
    BorderSizePixel = 0
},root)

round(bubble,50)
outline(bubble)

-- PAINEL MENOR
local panel = make("Frame", {
    Size = UDim2.fromOffset(310,380),
    Position = UDim2.new(0.5,-155,0.5,-190),
    BackgroundColor3 = DARK,
    BorderSizePixel = 0,
    Visible = false,
    ClipsDescendants = true
},root)

round(panel,18)
outline(panel)

-- CABECALHO
local header = make("Frame", {
    Size = UDim2.new(1,0,0,53),
    BackgroundColor3 = Color3.fromRGB(15,35,68),
    BorderSizePixel = 0
},panel)

round(header,16)

local profile = make("ImageLabel", {
    Size = UDim2.fromOffset(36,36),
    Position = UDim2.fromOffset(9,8),
    BackgroundColor3 = BLUE,
    Image = avatar,
    BorderSizePixel = 0
},header)

round(profile,50)

make("TextLabel", {
    Size = UDim2.new(1,-115,0,23),
    Position = UDim2.fromOffset(53,5),
    BackgroundTransparency = 1,
    Text = "B1 GPT 1.5",
    TextColor3 = WHITE,
    TextSize = 16,
    Font = Enum.Font.GothamBold,
    TextXAlignment = Enum.TextXAlignment.Left
},header)

make("TextLabel", {
    Size = UDim2.new(1,-115,0,16),
    Position = UDim2.fromOffset(53,27),
    BackgroundTransparency = 1,
    Text = "Sua IA sempre com voce!",
    TextColor3 = Color3.fromRGB(145,190,255),
    TextSize = 9,
    Font = Enum.Font.Gotham
},header)

local minimize = make("TextButton", {
    Size = UDim2.fromOffset(27,27),
    Position = UDim2.new(1,-62,0,12),
    BackgroundColor3 = Color3.fromRGB(25,55,95),
    Text = "—",
    TextColor3 = WHITE,
    TextSize = 18,
    Font = Enum.Font.GothamBold
},header)

round(minimize,8)

local close = make("TextButton", {
    Size = UDim2.fromOffset(27,27),
    Position = UDim2.new(1,-32,0,12),
    BackgroundColor3 = Color3.fromRGB(115,35,55),
    Text = "×",
    TextColor3 = WHITE,
    TextSize = 19,
    Font = Enum.Font.GothamBold
},header)

round(close,8)

-- MENSAGENS
local messageArea = make("Frame", {
    Size = UDim2.new(1,-14,1,-111),
    Position = UDim2.fromOffset(7,60),
    BackgroundColor3 = Color3.fromRGB(5,12,27),
    BackgroundTransparency = 0.12,
    ClipsDescendants = true,
    BorderSizePixel = 0
},panel)

round(messageArea,12)

-- ESTRELAS
local starsLayer = make("Frame", {
    Size = UDim2.fromScale(1,1),
    BackgroundTransparency = 1,
    ClipsDescendants = true,
    ZIndex = 1
},messageArea)

for i = 1,40 do
    local size = math.random(2,4)

    local star = make("Frame", {
        Size = UDim2.fromOffset(size,size),
        Position = UDim2.fromScale(math.random(),math.random()),
        BackgroundColor3 = Color3.fromRGB(145,195,255),
        BackgroundTransparency = math.random(1,5)/10,
        BorderSizePixel = 0,
        ZIndex = 1
    },starsLayer)

    round(star,10)

    task.spawn(function()
        while star.Parent do
            local move = TweenService:Create(
                star,
                TweenInfo.new(
                    math.random(3,8),
                    Enum.EasingStyle.Sine
                ),
                {
                    Position = UDim2.fromScale(
                        math.random(),
                        math.random()
                    )
                }
            )

            move:Play()
            move.Completed:Wait()
        end
    end)
end

local messages = make("ScrollingFrame", {
    Size = UDim2.fromScale(1,1),
    BackgroundTransparency = 1,
    BorderSizePixel = 0,
    ScrollBarThickness = 3,
    ScrollBarImageColor3 = BLUE,
    CanvasSize = UDim2.new(),
    AutomaticCanvasSize = Enum.AutomaticSize.Y,
    ZIndex = 2
},messageArea)

make("UIListLayout", {
    Padding = UDim.new(0,8),
    SortOrder = Enum.SortOrder.LayoutOrder
},messages)

make("UIPadding", {
    PaddingTop = UDim.new(0,8),
    PaddingBottom = UDim.new(0,8),
    PaddingLeft = UDim.new(0,7),
    PaddingRight = UDim.new(0,7)
},messages)

-- ADICIONAR MENSAGEM
local function addMessage(message,isAI)
    local holder = make("Frame", {
        Size = UDim2.new(1,-4,0,0),
        AutomaticSize = Enum.AutomaticSize.Y,
        BackgroundColor3 = isAI
            and Color3.fromRGB(14,34,62)
            or Color3.fromRGB(24,83,155),
        BackgroundTransparency = 0.08,
        BorderSizePixel = 0,
        ZIndex = 3
    },messages)

    round(holder,10)

    local label = make("TextLabel", {
        Size = UDim2.new(1,-16,0,0),
        Position = UDim2.fromOffset(8,7),
        AutomaticSize = Enum.AutomaticSize.Y,
        BackgroundTransparency = 1,
        Text = tostring(message),
        TextWrapped = true,
        TextXAlignment = Enum.TextXAlignment.Left,
        TextYAlignment = Enum.TextYAlignment.Top,
        TextColor3 = WHITE,
        TextSize = 11,
        Font = Enum.Font.Gotham,
        ZIndex = 4
    },holder)

    local copy = make("TextButton", {
        Size = UDim2.fromOffset(58,21),
        Position = UDim2.new(1,-65,1,-25),
        BackgroundColor3 = BLUE,
        Text = "COPIAR",
        TextColor3 = WHITE,
        TextSize = 9,
        Font = Enum.Font.GothamBold,
        ZIndex = 5
    },holder)

    round(copy,6)

    make("UIPadding", {
        PaddingBottom = UDim.new(0,29)
    },holder)

    copy.MouseButton1Click:Connect(function()
        local fn = setclipboard or toclipboard

        if fn then
            local ok = pcall(fn,tostring(message))
            copy.Text = ok and "COPIADO" or "ERRO"
        else
            copy.Text = "INDISPONIVEL"
        end
    end)

    task.defer(function()
        messages.CanvasPosition = Vector2.new(
            0,
            math.max(0,messages.AbsoluteCanvasSize.Y)
        )
    end)
end

-- CAMPO DE TEXTO
local input = make("TextBox", {
    Size = UDim2.new(1,-91,0,34),
    Position = UDim2.new(0,7,1,-43),
    BackgroundColor3 = Color3.fromRGB(17,34,61),
    PlaceholderText = "Digite sua mensagem...",
    Text = "",
    TextColor3 = WHITE,
    PlaceholderColor3 = Color3.fromRGB(145,165,195),
    TextSize = 10,
    Font = Enum.Font.Gotham,
    ClearTextOnFocus = false
},panel)

round(input,9)

local send = make("TextButton", {
    Size = UDim2.fromOffset(76,34),
    Position = UDim2.new(1,-83,1,-43),
    BackgroundColor3 = BLUE,
    Text = "ENVIAR",
    TextColor3 = WHITE,
    TextSize = 10,
    Font = Enum.Font.GothamBold
},panel)

round(send,9)

-- CONFIGURAR API
local keyWindow = make("Frame", {
    Size = UDim2.fromOffset(280,170),
    Position = UDim2.new(0.5,-140,0.5,-85),
    BackgroundColor3 = Color3.fromRGB(9,22,46),
    BorderSizePixel = 0,
    Visible = true
},root)

round(keyWindow,15)
outline(keyWindow)

make("TextLabel", {
    Size = UDim2.new(1,0,0,38),
    BackgroundTransparency = 1,
    Text = "B1 GPT | CONECTAR GEMINI",
    TextColor3 = WHITE,
    TextSize = 13,
    Font = Enum.Font.GothamBold
},keyWindow)

local keyInput = make("TextBox", {
    Size = UDim2.new(1,-24,0,36),
    Position = UDim2.fromOffset(12,45),
    BackgroundColor3 = Color3.fromRGB(18,39,72),
    PlaceholderText = "Cole sua chave API",
    Text = "",
    TextColor3 = WHITE,
    TextSize = 10,
    Font = Enum.Font.Gotham,
    ClearTextOnFocus = false
},keyWindow)

round(keyInput,8)

local connect = make("TextButton", {
    Size = UDim2.new(1,-24,0,32),
    Position = UDim2.fromOffset(12,91),
    BackgroundColor3 = BLUE,
    Text = "CONECTAR",
    TextColor3 = WHITE,
    TextSize = 11,
    Font = Enum.Font.GothamBold
},keyWindow)

round(connect,8)

local keyStatus = make("TextLabel", {
    Size = UDim2.new(1,-20,0,25),
    Position = UDim2.fromOffset(10,132),
    BackgroundTransparency = 1,
    Text = "Sua chave nao sera exibida no chat.",
    TextColor3 = Color3.fromRGB(150,185,225),
    TextSize = 9,
    Font = Enum.Font.Gotham
},keyWindow)

-- ARRASTAR
local dragging = false
local dragStart
local startPosition

header.InputBegan:Connect(function(obj)
    if obj.UserInputType == Enum.UserInputType.MouseButton1
    or obj.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = obj.Position
        startPosition = panel.Position
    end
end)

UIS.InputChanged:Connect(function(obj)
    if dragging and (
        obj.UserInputType == Enum.UserInputType.MouseMovement
        or obj.UserInputType == Enum.UserInputType.Touch
    ) then
        local delta = obj.Position - dragStart

        panel.Position = UDim2.new(
            startPosition.X.Scale,
            startPosition.X.Offset + delta.X,
            startPosition.Y.Scale,
            startPosition.Y.Offset + delta.Y
        )
    end
end)

UIS.InputEnded:Connect(function(obj)
    if obj.UserInputType == Enum.UserInputType.MouseButton1
    or obj.UserInputType == Enum.UserInputType.Touch then
        dragging = false
    end
end)

-- GEMINI
local history = {}
local busy = false

local function getAnswer(message)
    table.insert(history,{
        role = "user",
        parts = {{text = message}}
    })

    while #history > 12 do
        table.remove(history,1)
    end

    local wantsCode =
        message:lower():find("script")
        or message:lower():find("codigo")
        or message:lower():find("código")
        or message:lower():find("program")

    local instruction

    if wantsCode then
        instruction =
            "Responda em portugues. Forneca codigo completo "
            .. "quando solicitado, com instrucoes breves de uso."
    else
        instruction =
            "Responda em portugues de forma natural e curta."
    end

    local body = {
        system_instruction = {
            parts = {{text = instruction}}
        },
        contents = history,
        generationConfig = {
            temperature = 0.7,
            maxOutputTokens = wantsCode and 8192 or 300
        }
    }

    local ok,data = httpPost(
        "https://generativelanguage.googleapis.com/v1beta/models/"
        .. CHAT_MODEL .. ":generateContent",
        body
    )

    if not ok then return false,data end

    local parts = data.candidates
        and data.candidates[1]
        and data.candidates[1].content
        and data.candidates[1].content.parts

    if not parts then
        return false,"A API nao retornou conteudo."
    end

    local texts = {}

    for _,part in ipairs(parts) do
        if part.text then
            table.insert(texts,part.text)
        end
    end

    local answer = table.concat(texts,"\n")

    if answer == "" then
        return false,"Resposta vazia."
    end

    table.insert(history,{
        role = "model",
        parts = {{text = answer}}
    })

    return true,answer
end

-- CONECTAR
connect.MouseButton1Click:Connect(function()
    if keyInput.Text == "" then
        keyStatus.Text = "Digite sua chave API."
        return
    end

    API_KEY = keyInput.Text
    connect.Text = "CONECTANDO..."

    task.spawn(function()
        local ok,result = getAnswer(
            "Responda somente: B1 GPT conectado."
        )

        if ok then
            keyWindow.Visible = false
            panel.Visible = true
            addMessage(
                "Ola! Sou o B1 GPT. Como posso ajudar?",
                true
            )
        else
            keyStatus.Text = tostring(result):sub(1,65)
            connect.Text = "TENTAR NOVAMENTE"
        end
    end)
end)

-- ENVIAR MENSAGEM
local function sendMessage()
    if busy or API_KEY == "" then return end

    local message = input.Text

    if message:gsub("%s","") == "" then return end

    input.Text = ""
    addMessage(message,false)

    busy = true
    send.Text = "..."

    task.spawn(function()
        local ok,result = getAnswer(message)

        addMessage(
            ok and result or ("Erro: "..tostring(result)),
            true
        )

        busy = false
        send.Text = "ENVIAR"
    end)
end

send.MouseButton1Click:Connect(sendMessage)

input.FocusLost:Connect(function(enter)
    if enter then
        sendMessage()
    end
end)

-- MINIMIZAR E ABRIR
minimize.MouseButton1Click:Connect(function()
    panel.Visible = false
    bubble.Visible = true
end)

close.MouseButton1Click:Connect(function()
    panel.Visible = false
    bubble.Visible = true
end)

bubble.MouseButton1Click:Connect(function()
    panel.Visible = true
    bubble.Visible = false
end)

-- INICIO
task.wait(1)
panel.Visible = false
keyWindow.Visible = true
