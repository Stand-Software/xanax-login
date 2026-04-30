local HttpService = game:GetService("HttpService")
local Players = game:GetService("Players")

-- Função universal para requisições HTTP em Exploits
local requestFunc = (syn and syn.request) or (http and http.request) or http_request or (fluxus and fluxus.request) or request
if not requestFunc then
    game.Players.LocalPlayer:Kick("Seu executor não suporta requisições HTTP (request).")
    return
end

-- URL da sua API local (Certifique-se de que o Node.js está rodando)
local API_URL = "http://189.84.242.115:5005/api/auth"

-- Carrega a UI (Você pode alterar isso para o link do Github se preferir)
-- Para testar localmente com o hub editado, você pode usar loadstring(readfile("hub.lua"))() se o seu executor permitir
local Hub = loadstring(game:HttpGet("https://raw.githubusercontent.com/Stand-Software/hub/refs/heads/main/README.md"))()
-- NOTA: Se você não enviou a versão com CreateTextBox pro Github ainda, você precisa enviar para essa linha funcionar!

local Window = Hub:CreateWindow({
    Title = "Xanax Hub - Autenticação"
})

local LoginTab = Window:CreateTab("Login")

local username = ""
local password = ""

LoginTab:CreateLabel("Bem-vindo ao Xanax Hub")
LoginTab:CreateLabel("Por favor, insira suas credenciais.")

LoginTab:CreateTextBox({
    Name = "Username",
    Placeholder = "Seu usuário do painel",
    Callback = function(text)
        username = text
    end
})

LoginTab:CreateTextBox({
    Name = "Password",
    Placeholder = "Sua senha secreta",
    IsPassword = true,
    Callback = function(text)
        password = text
    end
})

local statusLabel = LoginTab:CreateLabel("Aguardando login...")

LoginTab:CreateButton({
    Name = "Fazer Login",
    Callback = function()
        if username == "" or password == "" then
            statusLabel.Text = "Erro: Preencha todos os campos!"
            return
        end

        statusLabel.Text = "Autenticando..."

        local body = HttpService:JSONEncode({
            username = username,
            password = password,
            robloxusername = Players.LocalPlayer.Name
        })

        local success, res = pcall(function()
            return requestFunc({
                Url = API_URL,
                Method = "POST",
                Headers = {
                    ["Content-Type"] = "application/json"
                },
                Body = body
            })
        end)

        if not success then
            statusLabel.Text = "Erro: Falha ao conectar ao servidor local."
            return
        end

        local resData = HttpService:JSONDecode(res.Body)

        if resData.success then
            statusLabel.Text = "Sucesso! Carregando Hub principal..."
            task.wait(1)
            
            -- Destruir GUI de Login
            local coreGui = game:GetService("CoreGui")
            local pg = Players.LocalPlayer:FindFirstChild("PlayerGui")
            local hubGui = coreGui:FindFirstChild("XanaxHub_V2") or (pg and pg:FindFirstChild("XanaxHub_V2"))
            if hubGui then hubGui:Destroy() end
            
            -- Carregar o Hub principal
            loadstring(game:HttpGet("https://raw.githubusercontent.com/Stand-Software/xanax1.0/refs/heads/main/README.md"))()
        else
            -- Exibir mensagem do servidor (HWID incorreto, senha incorreta, etc)
            statusLabel.Text = "Erro: " .. tostring(resData.message)
        end
    end
})

local MiscTab = Window:CreateTab("Misc")
MiscTab:CreateButton({
    Name = "Fechar Hub",
    Callback = function()
        local coreGui = game:GetService("CoreGui")
        local pg = Players.LocalPlayer:FindFirstChild("PlayerGui")
        local hubGui = coreGui:FindFirstChild("XanaxHub_V2") or (pg and pg:FindFirstChild("XanaxHub_V2"))
        if hubGui then hubGui:Destroy() end
    end
})
