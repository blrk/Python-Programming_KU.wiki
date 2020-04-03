### Create Text, Combobox and Listbox 
```python
from tkinter import *
from tkinter.ttk import Combobox

def b1Action():
    data = "address:" + tb1.get(1.0,END) + "\n" + "Country Travelled:" + c1.get() + "\n" + "City Travelled:" 
    lbdata = ''
    for i in lb1.curselection():
        lbdata += lb1.get(i) + ","
    data += lbdata
    messagebox.showinfo(title="data",message=data)

win = Tk()
win.title("demo-List-combo-multi-line-text")
win.geometry('400x350')

l1 = Label(win, text="Address",fg='blue', font=('Arial',12))
l1.grid(row=0,column=0, padx=5, pady=5)

tb1 = Text(win, width=20, height=5, font=('Arial',12))
tb1.grid(row=0,column=1, padx=5, pady=5)

l2 = Label(win, text="Last traveled Country",fg='blue', font=('Arial',12))
l2.grid(row=1,column=0, padx=5, pady=5)

c1 = Combobox(win, width=15)
c1['values']=('China', 'Italy', 'USA', 'UAE')
c1.current(0)
c1.grid(row=1,column=1, padx=5, pady=5, sticky='W')

l3 = Label(win, text="City Travelled",fg='blue', font=('Arial',12))
l3.grid(row=2,column=0, padx=5, pady=5)

lb1 = Listbox(win, selectmode=MULTIPLE)
city_list = ['Delhi','Mumbai','Chennai','Bangalore']
for i in city_list:
    lb1.insert('end',i)
lb1.grid(row=2,column=1, padx=5, pady=5, sticky=W)

b1 = Button(win, text="submit", fg='blue', font=('Arial',12), command=b1Action)
b1.grid(row=3,column=1, padx=5, pady=5)

win.mainloop()
```
