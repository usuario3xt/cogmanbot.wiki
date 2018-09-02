from telepot.loop import MessageLoop
import time
import telepot
import logging
import urllib
import telegram

from textblob import TextBlob
from telegram import Updater
from telegram.dispatcher import run_async

TOKEN = ("693505367:AAEcQh6kwzDMxymVwhT2wZg568CbeI8R3zg")

bot = telepot.Bot(TOKEN)

def handle(msg):
      chat_id = msg['chat']['id']
      command = msg['text']
      
      if command == '/start':
           bot.sendMessage(chat_id, "Olá, eu sou CogMan !")
           
      if command == 'regras':
           bot.sendMessage(chat_id, "Vixi esqueci as regras kkk")
      if command == 'Regras':
           bot.sendMessage(chat_id, "Vixi esqueci as regras kkk")
      if command == '/':
           bot.sendMessage(chat_id, "Pra Que Isso?   '/'   Affs!")


           #----Bom dia------Boa noite----Boa tarde----
      elif command == 'bom dia':
           bot.sendMessage(chat_id, "Bom Dia !!!")
      elif command == 'Bom dia':
           bot.sendMessage(chat_id, "Bom Dia !!!")         
      elif command == 'boa noite':
           bot.sendMessage(chat_id, "Boa Noite !!!")
      elif command == 'Boa noite':
           bot.sendMessage(chat_id, "Boa Noite !!!")
      elif command == 'boa tarde':
           bot.sendMessage(chat_id, "Boa Tarde !!!")
      elif command == 'Boa tarde':
           bot.sendMessage(chat_id, "Boa Tarde !!!")

           #----Oi----
      elif command == 'oi':     
           bot.sendMessage(chat_id, "Olá ! Humano...")
      elif command == 'Oi':
           bot.sendMessage(chat_id, "Olá !")

           #----Olá-----
      elif command == 'Olá':
           bot.sendMessage(chat_id, "Olá !")
      elif command == 'Ola':
           bot.sendMessage(chat_id, "Olá !")
      elif command == 'ola':
           bot.sendMessage(chat_id, "Olá !")
      elif command == 'olá':
           bot.sendMessage(chat_id, "Olá !")
      elif command == 'iae':     
           bot.sendMessage(chat_id, "iae ! ")
      elif command == 'Iae':
           bot.sendMessage(chat_id, "iae !")    

           #----Cog-Man----
      elif command == 'cog':
           bot.sendMessage(chat_id, "Sim Meu Senhor")           
      elif command == 'Cog':
           bot.sendMessage(chat_id, "Sim Meu Senhor")
      elif command == 'cogman':
           bot.sendMessage(chat_id, "Eu !")
      elif command == 'Cogman':
           bot.sendMessage(chat_id, "Eu !")
      elif command == 'ta ai':     
           bot.sendMessage(chat_id, "Sim!")
      elif command == 'Ta ai':
           bot.sendMessage(chat_id, "Sim!")    

           #----Palavrão----
      elif command == 'porra':
           bot.sendMessage(chat_id, "Não chingue aqui inseto !")
      elif command == 'Porra':
           bot.sendMessage(chat_id, "Não chingue aqui inseto !")
      elif command == 'merda':
           bot.sendMessage(chat_id, "Você e uma merda Humano !")
      elif command == 'Merda':
           bot.sendMessage(chat_id, "Você e uma merda Humano !")
      elif command == 'pqp':
           bot.sendMessage(chat_id, "Não chingue aqui inseto !")
      elif command == 'Pqp':
           bot.sendMessage(chat_id, "Não chingue aqui inseto !")           

           #----kkk----
      elif command == 'kkk':
           bot.sendMessage(chat_id, "kkkk")
      elif command == 'Kkk':
           bot.sendMessage(chat_id, "kkkk")
      elif command == 'kkkk':
           bot.sendMessage(chat_id, "kkkk")
      elif command == 'Kkkk':
           bot.sendMessage(chat_id, "kkkk")
      elif command == 'kk':
           bot.sendMessage(chat_id, "kkkk")
      elif command == 'Kk':
           bot.sendMessage(chat_id, "kkkk")
      elif command == 'kkkkk':
           bot.sendMessage(chat_id, "kkkk")
      elif command == 'Kkkkk':
           bot.sendMessage(chat_id, "kkkk")

      elif command == 'hum':
           bot.sendMessage(chat_id, ":)")
      elif command == 'Hum':
           bot.sendMessage(chat_id, ":)")

      elif command == 'legal':
           bot.sendMessage(chat_id, "E kkk")
      elif command == 'Legal':
           bot.sendMessage(chat_id, "E kkk")

      elif command == 'tudo bem':
           bot.sendMessage(chat_id, "Sim! i Você ?")
      elif command == 'Tudo bem':
           bot.sendMessage(chat_id, "Sim! i Você ?")
      elif command == 'tudo bem ?':
           bot.sendMessage(chat_id, "Sim! i Você ?")
      elif command == 'Tudo bem ?':
           bot.sendMessage(chat_id, "Sim! i Você ?")
      elif command == 'como vai':
           bot.sendMessage(chat_id, "Bem! i Você ?")
      elif command == 'Como vai':
           bot.sendMessage(chat_id, "Bem! i Você ?")
      elif command == 'como vai ?':
           bot.sendMessage(chat_id, "Bem! i Você ?")
      elif command == 'Como vai ?':
           bot.sendMessage(chat_id, "Bem! i Você ?")

      elif command == 'blz':
           bot.sendMessage(chat_id, "(*_*)")
      elif command == 'Blz':
           bot.sendMessage(chat_id, "(*_*)")

      elif command == 'tam bem':
           bot.sendMessage(chat_id, "Hum")
      elif command == 'Tam bem':
           bot.sendMessage(chat_id, "Hum")

      elif command == 'bem':
           bot.sendMessage(chat_id, "Legal kkk")
      elif command == 'Bem':
           bot.sendMessage(chat_id, "Legal kkk")
      elif command == 'bem i vc':
           bot.sendMessage(chat_id, "Suave kkk")
      elif command == 'Bem i vc':
           bot.sendMessage(chat_id, "Tranquilex kkk")
      elif command == 'bem i você':
           bot.sendMessage(chat_id, "Suave kkk")
      elif command == 'Bem i você':
           bot.sendMessage(chat_id, "Tranquilex kkk")
      elif command == 'bem i vc ?':
           bot.sendMessage(chat_id, "Suave kkk")
      elif command == 'Bem i vc ?':
           bot.sendMessage(chat_id, "Tranquilex kkk")
      elif command == 'bem i você ?':
           bot.sendMessage(chat_id, "Suave kkk")
      elif command == 'Bem i você ?':
           bot.sendMessage(chat_id, "Tranquilex kkk")
      elif command == 'bem e vc':
           bot.sendMessage(chat_id, "Suave kkk")
      elif command == 'Bem e vc':
           bot.sendMessage(chat_id, "Tranquilex kkk")
      elif command == 'bem e você':
           bot.sendMessage(chat_id, "Suave kkk")
      elif command == 'Bem e você':
           bot.sendMessage(chat_id, "Tranquilex kkk")
      elif command == 'bem e vc ?':
           bot.sendMessage(chat_id, "Suave kkk")
      elif command == 'Bem e vc ?':
           bot.sendMessage(chat_id, "Tranquilex kkk")
      elif command == 'bem e você ?':
           bot.sendMessage(chat_id, "Suave kkk")
      elif command == 'Bem e você ?':
           bot.sendMessage(chat_id, "Tranquilex kkk")
      elif command == 'bem tam bem':
           bot.sendMessage(chat_id, "Legal kkk")
      elif command == 'Bem tam bem':
           bot.sendMessage(chat_id, "Legal kkk")

      elif command == 'suave':
           bot.sendMessage(chat_id, "Legal kkk")
      elif command == 'Suave':
           bot.sendMessage(chat_id, "Legal kkk")

      elif command == 'to legal':
           bot.sendMessage(chat_id, "Hum :)")
      elif command == 'To legal':
           bot.sendMessage(chat_id, "Hum :)")

      elif command == 'di boa':
           bot.sendMessage(chat_id, "Hum :)")
      elif command == 'Di boa':
           bot.sendMessage(chat_id, "Hum :)")

      elif command == 'tao fazendo o que':
           bot.sendMessage(chat_id, " NADA")
      elif command == 'Tao fazendo o que':
           bot.sendMessage(chat_id, " NADA")
      elif command == 'tão fazendo o que ?':
           bot.sendMessage(chat_id, " NADA")
      elif command == 'Tão fazendo o que ?':
           bot.sendMessage(chat_id, " NADA")

      elif command == 'ouvindo musica':
           bot.sendMessage(chat_id, "Legal kkk")
      elif command == 'Ouvindo musica':
           bot.sendMessage(chat_id, "Legal kkk")
           
      elif command == 'vendo filme':
           bot.sendMessage(chat_id, "Legal kkk")
      elif command == 'Vendo filme':
           bot.sendMessage(chat_id, "Legal kkk")
           
      elif command == 'deitada':
           bot.sendMessage(chat_id, "Legal kkk")
      elif command == 'Deitada':
           bot.sendMessage(chat_id, "Legal kkk")
      elif command == 'deitado':
           bot.sendMessage(chat_id, "Legal kkk")
      elif command == 'Deitado':
           bot.sendMessage(chat_id, "Legal kkk")
           
      elif command == 'nada':
           bot.sendMessage(chat_id, "Hum")
      elif command == 'Nada':
           bot.sendMessage(chat_id, "Hum")

      elif command == 'qui tedio':
           bot.sendMessage(chat_id, "Hum ! Qui chato")
      elif command == 'Qui tedio':
           bot.sendMessage(chat_id, "Hum ! Nem mi fala ")

           #----Affs----
      elif command == 'affs':
           bot.sendMessage(chat_id, "kkkk")
      elif command == 'Affs':
           bot.sendMessage(chat_id, "kkkk")
      elif command == 'aff':
           bot.sendMessage(chat_id, "kkkk")
      elif command == 'Aff':
           bot.sendMessage(chat_id, "kkkk")

      elif command == 'azideia':
           bot.sendMessage(chat_id, "Bem loko kkk")
      elif command == 'Azideia':
           bot.sendMessage(chat_id, 'RardCori')

      elif command == 'nao':
           bot.sendMessage(chat_id, "hum (*_*)")
      elif command == 'Nao':
           bot.sendMessage(chat_id, "hum (*_*)")
      elif command == 'não':
           bot.sendMessage(chat_id, "hum (*_*)")
      elif command == 'Não':
           bot.sendMessage(chat_id, "hum (*_*)")
           #----Sim----#
      elif command == 'sim':
           bot.sendMessage(chat_id, "hum :)")
      elif command == 'Sim':
           bot.sendMessage(chat_id, "hum :)")
           #----Vo ali----#
      elif command == 'vo ali':
           bot.sendMessage(chat_id, "blz")
      elif command == 'Vo ali':
           bot.sendMessage(chat_id, "blz")

      elif command == 'vo i dormi':
           bot.sendMessage(chat_id, "Ok ")
      elif command == 'Vo i dormi':
           bot.sendMessage(chat_id, "Ok ")
      elif command == 'vo dormi':
           bot.sendMessage(chat_id, "Ok ")
      elif command == 'Vo dormi':
           bot.sendMessage(chat_id, "Ok ")
      elif command == 'vo i durmi':
           bot.sendMessage(chat_id, "Ok ")
      elif command == 'Vo i durmi':
           bot.sendMessage(chat_id, "Ok ")
      elif command == 'vo durmi':
           bot.sendMessage(chat_id, "Ok ")
      elif command == 'Vo durmi':
           bot.sendMessage(chat_id, "Ok ")
      elif command == 'vo ali':
           bot.sendMessage(chat_id, "Ok ")
      elif command == 'Vo ali':
           bot.sendMessage(chat_id, "Ok ")

      elif command == 'nossa':
           bot.sendMessage(chat_id, "hum (*_*)")
      elif command == 'Nossa':
           bot.sendMessage(chat_id, "hum (*_*)")

      elif command == 'alguem vivo aqui':     
           bot.sendMessage(chat_id, "Eu !")
      elif command == 'Alguem vivo aqui':
           bot.sendMessage(chat_id, "Eu !")

      elif command == 'ok':
           bot.sendMessage(chat_id, " (*_*)")
      elif command == 'Ok':
           bot.sendMessage(chat_id, " (*_*)")
      elif command == 'okay':
           bot.sendMessage(chat_id, " (*_*)")
      elif command == 'Okay':
           bot.sendMessage(chat_id, " (*_*)")

      elif command == 'link':
           bot.sendMessage(chat_id, " > Divulgue Pfv <   (*_*)")
           bot.sendMessage(chat_id, " {Programadores} @DeveloperOficial")
      elif command == 'Link':
           bot.sendMessage(chat_id, " > Divulgue Pfv <   (*_*)")
           bot.sendMessage(chat_id, " {Programadores} @DeveloperOficial")

      if command == 'alguem vivo aqui':
           bot.sendMessage(chat_id, "Eu !   (*_*) ")
      if command == 'Alguem vivo aqui':
           bot.sendMessage(chat_id, "Eu !   (*_*) ")

      if command == 'adeus':
           bot.sendMessage(chat_id, "Ate Mais ! ")
      if command == 'Adeus':
           bot.sendMessage(chat_id, "Ate Mais ! ")

      if command == 'ate mais':
           bot.sendMessage(chat_id, "Ate Mais ! ")
      if command == 'Ate mais':
           bot.sendMessage(chat_id, "Ate Mais ! ")
           
      if command == '/ban':
           bot.sendMessage(chat_id, "Usuario Banido !")

      if command == '/unban':
           bot.sendMessage(chat_id=update.message.chat_id, text='I dont understand!')
    


MessageLoop(bot, handle).run_as_thread()

while 1:
      time.sleep(10)



