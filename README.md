# Densitometry AI

**Medical imaging · Лидеры цифровой трансформации 2026 · Team hackathon prototype**

Веб-интерфейс сервиса контроля качества денситометрических исследований. Пакетная загрузка DICOM, визуализация критериев качества позвоночника и тазобедренных суставов, выгрузка отчёта XLSX.

## Features
- Drag-and-drop нескольких DICOM-файлов.
- Отправка файлов через REST API (multipart/form-data).
- Типизированная таблица результатов: Study UID, позиционирование, артефакты, ROI, баллы и заключения.
- Экспорт результатов в Excel.
- Демонстрационный режим без сервера.

## Quick start (demo)
Node.js 20+ и npm.

```bash
cd frontend
npm ci
cp .env.example .env.local
npm run dev
```

Откройте адрес из вывода Vite (обычно http://localhost:5173). В примере окружения включён `VITE_USE_MOCK=1`. Для сборки: `npm run build`.

## API integration
Установите `VITE_USE_MOCK=0` и `VITE_API_URL` на адрес доступного сервера. Клиент отправляет POST с полем `files` и ожидает JSON-массив результатов, описанных в [types.ts](frontend/src/types.ts). Реальный сервер должен самостоятельно обеспечить CORS, авторизацию, безопасность и обработку файлов.

## Stack
React · TypeScript · Vite · Tailwind CSS · REST API · SheetJS · DICOM.

## Scope
Репозиторий содержит frontend-прототип. Обученной ML-модели и рабочего API-сервера в этой версии нет. Mock-режим генерирует случайные демонстрационные значения, которые не являются медицинскими заключениями. Не загружайте реальные данные пациентов в публичные сервисы.

[Проект в портфолио](https://viktoriavodovozova.github.io/projects/densitometry/)
