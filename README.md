idade = int(input("Informe sua idade"))
cracha = input("Possui cracha? (sim/nao):").lower() == "sim"
nivel = int(input("nivel de acesso (1,2 ou 3):"))
horario = input ("esta em horario de trabalho? (sim/nao):").lower() == "sim"
bloqueado = input("esta bloqueado no sistema? (sim/nao):").lower() == "sim"

if bloqueado:
    print("acesso negado")
elif idade < 16:
    print("acesso negado")

elif idade >= 16 and idade < 18:
    if(cracha and horario) or acesso == 3:
        if acesso == 2 or acesso == 3:
            print("acesso restrito")
        else:
            print("acesso negado")
    else:
        print("acesso negado")

else:
    if(cracha and horario) or ("acesso") == 3:
        print("acesso liberado")
    else:
        print("acesso liberado")
