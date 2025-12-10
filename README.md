--[[
  Menu Simples com Bypass de Senha
  Para uso educativo. Adapte conforme suas necessidades!
--]]

local senha_correta = "2011"

function pedirSenha()
    print("Digite a senha para acessar o menu:")
    local senha = io.read() -- Para ambiente do Delta, substitua por input da interface
    if senha == senha_correta then
        return true
    else
        print("Senha incorreta!")
        return false
    end
end

function mostrarMenu()
    print("=== MENU ===")
    print("1. Opção 1")
    print("2. Opção 2")
    print("3. Sair")
    print("Escolha uma opção:")
    local escolha = io.read()
    if escolha == "1" then
        print("Você escolheu a Opção 1.")
        -- ação para opção 1
    elseif escolha == "2" then
        print("Você escolheu a Opção 2.")
        -- ação para opção 2
    elseif escolha == "3" then
        print("Saindo...")
    else
        print("Opção inválida.")
    end
end

if pedirSenha() then
    mostrarMenu()
end
