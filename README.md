"""
Дневник производственной практики
Единый файл программы. Запуск: python diary.py
Данные сохраняются в diary.json
Отчёт создаётся по команде из меню
"""

import json
import os
from datetime import datetime


class DiaryEntry:
    """Модель одной записи дневника."""
    def __init__(self, entry_id, date, description, notes=""):
        self.id = entry_id
        self.date = date
        self.description = description
        self.notes = notes

    def to_dict(self):
        """Сериализация в словарь для JSON."""
        return {
            "id": self.id,
            "date": self.date,
            "description": self.description,
            "notes": self.notes
        }

    @classmethod
    def from_dict(cls, data):
        """Создание объекта из словаря."""
        return cls(data["id"], data["date"], data["description"], data.get("notes", ""))


class DiaryManager:
    """Управление коллекцией записей и файловым хранилищем."""
    def __init__(self, filename="diary.json"):
        self.filename = filename
        self.entries = []
        self.load_from_file()

    def _get_next_id(self):
        """Генерация нового ID для записи."""
        if not self.entries:
            return 1
        return max(entry.id for entry in self.entries) + 1

    def add_entry(self, date, description, notes):
        """Добавление новой записи с проверкой даты."""
        try:
            datetime.strptime(date, "%d.%m.%Y")
        except ValueError:
            print("Ошибка: неверный формат даты. Используйте ДД.ММ.ГГГГ")
            return False
        new_id = self._get_next_id()
        entry = DiaryEntry(new_id, date, description, notes)
        self.entries.append(entry)
        self.save_to_file()
        print("Запись успешно добавлена.")
        return True

    def get_all_entries(self):
        """Возвращает все записи."""
        return self.entries

    def update_entry(self, entry_id, date=None, description=None, notes=None):
        """Обновление полей записи по ID."""
        for entry in self.entries:
            if entry.id == entry_id:
                if date:
                    try:
                        datetime.strptime(date, "%d.%m.%Y")
                        entry.date = date
                    except ValueError:
                        print("Ошибка: неверный формат даты. Обновление отменено.")
                        return False
                if description:
                    entry.description = description
                if notes is not None:
                    entry.notes = notes
                self.save_to_file()
                print("Запись обновлена.")
                return True
        print("Запись с таким ID не найдена.")
        return False

    def delete_entry(self, entry_id):
        """Удаление записи по ID."""
        for i, entry in enumerate(self.entries):
            if entry.id == entry_id:
                del self.entries[i]
                self.save_to_file()
                print("Запись удалена.")
                return True
        print("Запись с таким ID не найдена.")
        return False

    def search_entries(self, keyword):
        """Поиск записей по ключевому слову в описании и заметках."""
        keyword_lower = keyword.lower()
        results = []
        for entry in self.entries:
            if (keyword_lower in entry.description.lower() or
                keyword_lower in entry.notes.lower()):
                results.append(entry)
        return results

    def save_to_file(self):
        """Сохранение всех записей в JSON-файл."""
        data = [entry.to_dict() for entry in self.entries]
        with open(self.filename, "w", encoding="utf-8") as f:
            json.dump(data, f, ensure_ascii=False, indent=4)

    def load_from_file(self):
        """Загрузка записей из JSON-файла (если он существует)."""
        if not os.path.exists(self.filename):
            self.entries = []
            return
        with open(self.filename, "r", encoding="utf-8") as f:
            try:
                data = json.load(f)
                self.entries = [DiaryEntry.from_dict(item) for item in data]
            except json.JSONDecodeError:
                self.entries = []

    def generate_report(self, output_filename="report.txt"):
        """Формирование текстового отчёта по всем записям."""
        if not self.entries:
            print("Нет записей для отчёта.")
            return
        with open(output_filename, "w", encoding="utf-8") as f:
            f.write("ОТЧЁТ ПО ПРОИЗВОДСТВЕННОЙ ПРАКТИКЕ\n")
            f.write("=" * 40 + "\n\n")
            for entry in sorted(self.entries, key=lambda e: e.date):
                f.write(f"Дата: {entry.date}\n")
                f.write(f"Выполненные работы: {entry.description}\n")
                if entry.notes:
                    f.write(f"Заметки: {entry.notes}\n")
                f.write("-" * 30 + "\n")
        print(f"Отчёт сохранён в файл {output_filename}")


def print_menu():
    """Вывод главного меню."""
    print("\n=== ДНЕВНИК ПРАКТИКИ ===")
    print("1. Добавить запись")
    print("2. Показать все записи")
    print("3. Редактировать запись")
    print("4. Удалить запись")
    print("5. Поиск записей")
    print("6. Сгенерировать отчёт")
    print("7. Выход")


def main():
    manager = DiaryManager()
    while True:
        print_menu()
        choice = input("Выберите действие: ").strip()
        if choice == "1":
            date = input("Введите дату (ДД.ММ.ГГГГ): ")
            desc = input("Описание выполненных работ: ")
            notes = input("Заметки (необязательно): ")
            manager.add_entry(date, desc, notes)
        elif choice == "2":
            entries = manager.get_all_entries()
            if not entries:
                print("Записей пока нет.")
            else:
                for e in entries:
                    print(f"[ID:{e.id}] {e.date} | {e.description} | Заметки: {e.notes}")
        elif choice == "3":
            try:
                eid = int(input("Введите ID записи для редактирования: "))
            except ValueError:
                print("ID должен быть числом.")
                continue
            date = input("Новая дата (оставьте пустым, если не меняется): ")
            desc = input("Новое описание (оставьте пустым, если не меняется): ")
            notes = input("Новые заметки (оставьте пустым, если не меняется): ")
            manager.update_entry(eid, date or None, desc or None, notes or None)
        elif choice == "4":
            try:
                eid = int(input("Введите ID записи для удаления: "))
            except ValueError:
                print("ID должен быть числом.")
                continue
            manager.delete_entry(eid)
        elif choice == "5":
            keyword = input("Введите ключевое слово для поиска: ")
            results = manager.search_entries(keyword)
            if results:
                print(f"Найдено записей: {len(results)}")
                for e in results:
                    print(f"[ID:{e.id}] {e.date} | {e.description} | Заметки: {e.notes}")
            else:
                print("Ничего не найдено.")
        elif choice == "6":
            fname = input("Имя файла отчёта (по умолчанию report.txt): ").strip()
            if not fname:
                fname = "report.txt"
            manager.generate_report(fname)
        elif choice == "7":
            print("До свидания!")
            break
        else:
            print("Неверный выбор. Попробуйте снова.")


if __name__ == "__main__":
    main()
