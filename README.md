# codealpha_tasks
print("chatbot: If you don't think you need to know anything else from me,type 'bye' to exit")

while True:
    user = input("you: ").lower()
    
    if user in ["hello", "hi", "hey"]:
        print("chatbot: Hi there!")
    elif user in ["how are you", "how are you doing"]:
        print("chatbot: I'm fine, thanks☺️! How about you?")
    elif user in ["i'm fine", "fine", "good","doing well","great"]:
        print("chatbot: That's nice to hear!")
    elif user in ["who are you", "what is your name"]:
        print("chatbot: I'm a chatbot created in Python")
    elif user in ["what is your age","age","how old are you"]:
    	print("chatbot: sorry,I can't tell my age")
    elif user in ["what are you doing"]:
        print("chatbot: Just chatting with you☺️")
    elif user in ["nice to meet you"]:
        print("chatbot: Nice to meet you too")
    elif user in ["where are you from"]:
        print("chatbot: I live inside your computer☺️")
    elif user in ["bye", "good bye", "see you"]:
        print("chatbot: Bye, it was nice chatting with you")
        break
    else:
        print("chatbot: Sorry, I don't understand that")
