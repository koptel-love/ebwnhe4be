# ebwnhe4be
import tkinter as tk
from tkinter import ttk, messagebox
import requests
import json
import os
from datetime import datetime

# Путь к файлу истории
HISTORY_FILE = "conversion_history.json"

class CurrencyConverter:
    def __init__(self, root):
        self.root = root
        self.root.title("Currency Converter")
        self.root.geometry("600x500")

        # Загрузка API‑ключа
        self.api_key = self.load_api_key()
        if not self.api_key:
            messagebox.showerror("Ошибка", "Не удалось загрузить API‑ключ!")
            root.quit()

        # Загрузка истории
        self.history = self.load_history()

        self.setup_ui()

    def load_api_key(self):
        """Загрузка API‑ключа из config.json"""
        try:
            with open("config.json", "r") as f:
                config = json.load(f)
                return config.get("api_key")
        except (FileNotFoundError, json.JSONDecodeError):
            return None

    def load_history(self):
        """Загрузка истории из JSON"""
        if os.path.exists(HISTORY_FILE):
            with open(HISTORY_FILE, "r", encoding="utf-8") as f:
                return json.load(f)
        return []

    def save_history(self):
        """Сохранение истории в JSON"""
        with open(HISTORY_FILE, "w", encoding="utf-8") as f:
            json.dump(self.history, f, ensure_ascii=False, indent=4)

    def setup_ui(self):
        # Фрейм ввода
        input_frame = ttk.Frame(self.root)
        input_frame.pack(pady=20)

        # Поле суммы
        ttk.Label(input_frame, text="Сумма:").grid(row=0, column=0, padx=5)
        self.amount_entry = ttk.Entry(input_frame, width=15)
        self.amount_entry.grid(row=0, column=1, padx=5)

        # Выбор валюты «из»
        ttk.Label(input_frame, text="Из:").grid(row=0, column=2, padx=5)
        self.from_var = tk.StringVar()
        self.from_combo = ttk.Combobox(
            input_frame,
            textvariable=self.from_var,
            values=["USD", "EUR", "GBP", "JPY", "RUB"],
            width=10
        )
        self.from_combo.set("USD")
        self.from_combo.grid(row=0, column=3, padx=5)

        # Выбор валюты «в»
        ttk.Label(input_frame, text="В:").grid(row=0, column=4, padx=5)
        self.to_var = tk.StringVar()
        self.to_combo = ttk.Combobox(
            input_frame,
            textvariable=self.to_var,
            values=["EUR", "USD", "GBP", "JPY", "RUB"],
            width=10
        )
        self.to_combo.set("EUR")
        self.to_combo.grid(row=0, column=5, padx=5)

        # Кнопка конвертации
        convert_button = ttk.Button(input_frame, text="Конвертировать", command=self.convert_currency)
        convert_button.grid(row=0, column=6, padx=5)

        # Результат
        self.result_label = ttk.Label(self.root, text="Результат: ", font=("Arial", 12))
        self.result_label.pack(pady=10)

        # Таблица истории
        columns = ("Дата", "Сумма", "Из", "В", "Результат")
        self.tree = ttk.Treeview(self.root, columns=columns, show="headings", height=15)
        for col in columns:
            self.tree.heading(col, text=col)
            self.tree.column(col, width=100)
        self.tree.pack(pady=10, padx=10, fill="both", expand=True)

        self.update_history_table()

    def validate_input(self, amount_str):
        """Проверка корректности ввода суммы"""
        try:
            amount = float(amount_str)
            if amount <= 0:
                raise ValueError("Сумма должна быть положительным числом")
            return amount
        except ValueError:
            messagebox.showerror("Ошибка", "Некорректная сумма!")
            return None

    def get_exchange_rate(self, from_currency, to_currency):
        """Получение курса через API"""
        try:
            url = f"https://api.exchangerate-api.com/v4/latest/{from_currency}"
            response = requests.get(url)
            data = response.json()

            if response.status_code == 200 and to_currency in data["rates"]:
                return data["rates"][to_currency]
            else:
                messagebox.showerror("Ошибка API", "Не удалось получить курс валют!")
                return None
        except requests.RequestException as e:
            messagebox.showerror("Ошибка сети", f"Не удалось подключиться к API: {e}")
            return None

    def convert_currency(self):
        """Конвертация валюты"""
        amount_str = self.amount_entry.get().strip()
        from_currency = self.from_var.get()
        to_currency = self.to_var.get()

        if not all([amount_str, from_currency, to_currency]):
            messagebox.showerror("Ошибка", "Все поля должны быть заполнены!")
            return

        amount = self.validate_input(amount_str)
        if amount is None:
            return

        rate = self.get_exchange_rate(from_currency, to_currency)
        if rate is None:
            return

        result = amount * rate

        # Отображение результата
        self.result_label.config(text=f"Результат: {result:.2f} {to_currency}")

        # Добавление в историю
        timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        history_entry = {
            "date": timestamp,
            "amount": amount,
            "from_currency": from_currency,
            "to_currency": to_currency,
            "result": result
        }
        self.history.append(history_entry)
        self.save_history()
        self.update_history_table()

    def update_history_table(self):
        """Обновление таблицы истории"""
        self.tree.delete(*self.tree.get_children())
        for entry in reversed(self.history[-50:]):  # Последние 50 записей
            self.tree.insert("", "end", values=(
                entry["date"],
                f"{entry['amount']:.2f}",
                entry["from_currency"],
                entry["to_currency"],
                f
