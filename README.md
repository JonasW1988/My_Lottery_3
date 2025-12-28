# My_Lottery_3
import flet as ft

def main(page: ft.Page):
    page.title = "የዕጣ መተግበሪያ"
    page.theme_mode = ft.ThemeMode.LIGHT
    
    selected_numbers = {} # ዳታቤዝ እዚህ ይተካ

    def submit_choice(e):
        num = num_input.value
        if num and num.isdigit() and 1 <= int(num) <= 100:
            res_text.value = f"ቁጥር {num} ተመርጧል! እባክዎ ክፍያ ይፈጽሙ።"
        else:
            res_text.value = "እባክዎ ከ1-100 ያለ ትክክለኛ ቁጥር ያስገቡ!"
        page.update()

    # UI ክፍሎች
    title = ft.Text("እንኳን ወደ ዕጣ መሳተፊያ አፕ መጡ", size=20, weight="bold")
    num_input = ft.TextField(label="የሚመርጡት ቁጥር (1-100)", width=300)
    submit_btn = ft.ElevatedButton("ቁጥር ያዝ", on_click=submit_choice)
    res_text = ft.Text("")

    page.add(title, num_input, submit_btn, res_text)

ft.app(target=main)
