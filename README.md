# multimedia Task 
M.E T
#ابراهيم عبد المنعم احمد علي
#سكشن 3
from tkinter import *
import webbrowser

root = Tk()
root.geometry('500x400')  
root.title('Home')

def fun():
    webbrowser.open('https://www.facebook.com/share/1Eyc2We9Hc/')

btn = Button(root,
             command=fun,
             text='click me',
             width=20,
             height=3,
             fg='yellow',
             bg='black',
             font=(30))
btn.pack()

root.mainloop()
