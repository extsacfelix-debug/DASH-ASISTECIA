<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dashboard de Asistencia de Técnicos</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <!-- Chosen Palette: Indigo -->
    <!-- Application Structure Plan: Se ha diseñado un dashboard de una sola página. La estructura prioriza la facilidad de uso: 1) Controles de filtrado (Año/Mes/Turno) en la parte superior para un control total e inmediato. 2) Tarjetas de KPI (Indicadores Clave de Rendimiento) que ofrecen un resumen instantáneo de la situación del mes y turno seleccionados. 3) Una sección principal con visualizaciones detalladas: un gráfico de barras para comparar el rendimiento entre técnicos y un gráfico de líneas para analizar tendencias diarias. 4) Una tabla de datos brutos al final para consultas específicas. Esta jerarquía (de lo general a lo específico) es un patrón de diseño probado para aplicaciones de análisis de datos, ya que permite al usuario entender el panorama general primero y luego explorar los detalles según su interés. -->
    <!-- Visualization & Content Choices: 1. Resumen Mensual (KPIs): Objetivo: Informar. Método: Tarjetas de texto dinámico. Interacción: Actualización al cambiar filtro. Justificación: Proporciona los datos más importantes de forma inmediata. 2. Desglose por Técnico: Objetivo: Comparar. Método: Gráfico de barras agrupadas (Chart.js/Canvas). Interacción: Tooltips al pasar el cursor, filtro por leyenda. Justificación: Es la mejor forma de comparar múltiples categorías (asistencia, falta, etc.) para cada técnico. 3. Tendencia Diaria: Objetivo: Analizar cambios en el tiempo. Método: Gráfico de líneas (Chart.js/Canvas). Interacción: Tooltips, filtro. Justificación: Muestra patrones y anomalías a lo largo del mes. 4. Tabla de Datos: Objetivo: Organizar/Consultar. Método: Tabla HTML dinámica. Interacción: Actualización con filtros. Justificación: Permite la verificación y el análisis granular de los datos. -->
    <!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f1f5f9;
        }
        .chart-container {
            position: relative;
            width: 100%;
            height: 400px;
            max-height: 50vh;
        }
    </style>
</head>
<body class="text-slate-800">

    <div class="container mx-auto p-4 sm:p-6 lg:p-8">
        
        <header class="mb-8">
            <h1 class="text-3xl font-bold text-slate-900">Asistencia MXCD10</h1>
            <p class="text-slate-600 mt-1">Un resumen interactivo de la asistencia del equipo de IP.</p>
        </header>

        <!-- Filtros -->
        <div class="bg-white p-4 rounded-lg shadow-md mb-8 flex flex-col sm:flex-row gap-4 items-center">
            <h2 class="text-lg font-semibold text-slate-700">Seleccionar Periodo:</h2>
            <div class="flex flex-col sm:flex-row gap-4">
                <select id="year-filter" class="w-full sm:w-auto bg-slate-50 border border-slate-300 text-slate-900 text-sm rounded-lg focus:ring-indigo-500 focus:border-indigo-500 block p-2.5"></select>
                <select id="month-filter" class="w-full sm:w-auto bg-slate-50 border border-slate-300 text-slate-900 text-sm rounded-lg focus:ring-indigo-500 focus:border-indigo-500 block p-2.5"></select>
                <select id="shift-filter" class="w-full sm:w-auto bg-slate-50 border border-slate-300 text-slate-900 text-sm rounded-lg focus:ring-indigo-500 focus:border-indigo-500 block p-2.5"></select>
            </div>
        </div>

        <!-- KPIs / Resumen Mensual -->
        <div id="kpi-container" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-6 mb-8">
        </div>

        <!-- Visualizaciones -->
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-8 mb-8">
            <div class="bg-white p-6 rounded-lg shadow-md">
                <h3 class="text-xl font-semibold mb-4 text-slate-900">Resumen por Técnico</h3>
                <p class="text-sm text-slate-600 mb-4">Comparativa de asistencias, faltas, descansos y vacaciones para cada técnico en el periodo seleccionado.</p>
                <div class="chart-container">
                    <canvas id="techSummaryChart"></canvas>
                </div>
            </div>
            <div class="bg-white p-6 rounded-lg shadow-md">
                <h3 class="text-xl font-semibold mb-4 text-slate-900">Tendencia Diaria de Asistencia</h3>
                 <p class="text-sm text-slate-600 mb-4">Visualización del número de técnicos presentes y ausentes cada día del mes.</p>
                <div class="chart-container">
                    <canvas id="dailyTrendChart"></canvas>
                </div>
            </div>
        </div>

        <!-- Tabla de Datos -->
        <div class="bg-white p-6 rounded-lg shadow-md">
            <h3 class="text-xl font-semibold mb-4 text-slate-900">Registro Detallado del Mes</h3>
            <p class="text-sm text-slate-600 mb-4">Datos completos del mes y turno seleccionado. Usa la leyenda: A (Asistió), F (Faltó), DL (Descanso Laborado), D (Descansó), V (Vacaciones).</p>
            <div class="overflow-x-auto">
                <table id="data-table" class="w-full text-sm text-left text-slate-500">
                    <thead id="data-table-head" class="text-xs text-slate-700 uppercase bg-slate-50">
                    </thead>
                    <tbody id="data-table-body">
                    </tbody>
                </table>
            </div>
        </div>
        <div id="no-data-message" class="hidden text-center mt-8 text-slate-600">No hay datos disponibles para el periodo seleccionado.</div>
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', function () {
            const attendanceData = {
                "2025": {
                    "9": [
                        { "day": 1, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: null, turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 2, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: null, turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 3, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: null, turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 4, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: null, turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 5, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "D", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: null, turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 6, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "D", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: null, turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 7, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "D", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 8, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 9, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 10, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 11, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 12, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 13, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 14, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 15, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 16, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 17, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 18, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 19, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 20, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 21, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 22, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 23, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 24, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 25, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 26, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 27, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 28, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 29, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 30, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        
                    ],
                    "10": [
                        { "day": 1, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: null, turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 2, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: null, turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 3, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: null, turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 4, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: null, turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 5, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "D", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: null, turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 6, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "D", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: null, turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 7, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "D", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 8, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 9, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 10, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 11, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 12, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 13, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 14, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 15, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 16, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 17, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 18, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 19, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 20, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 21, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 22, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 23, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 24, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 25, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 26, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 27, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 28, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 29, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 30, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        
                    ],
                    "11": [
                        { "day": 1, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: null, turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 2, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: null, turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 3, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: null, turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 4, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: null, turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 5, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "D", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: null, turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 6, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "D", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: null, turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 7, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "D", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 8, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 9, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 10, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 11, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 12, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 13, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 14, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 15, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 16, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 17, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 18, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 19, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 20, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 21, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 22, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 23, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 24, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 25, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 26, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 27, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 28, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 29, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 30, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        
                    ],
                    "12": [
                        { "day": 1, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: null, turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 2, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: null, turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 3, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: null, turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 4, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: null, turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 5, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "D", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: null, turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 6, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "D", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: null, turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 7, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "D", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 8, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 9, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 10, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 11, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 12, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 13, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 14, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 15, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 16, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 17, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 18, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 19, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 20, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 21, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 22, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 23, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 24, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 25, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 26, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 27, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 28, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 29, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        { "day": 30, "Obed": { status: "A", turno: "T1" }, "Nestor": { status: "A", turno: "T1" }, "Antonia": { status: "A", turno: "T1" }, "Luis Z": { status: "A", turno: "T1" }, "Daniel": { status: "A", turno: "T1" }, "Carlos": { status: "A", turno: "T2" }, "Jorge": { status: "A", turno: "T2" }, "Gabriel": { status: "A", turno: "T2" }, "Juan Pedro": { status: "A", turno: "T2" }, "Angel": { status: "A", turno: "T2" }, "Francisco": { status: "A", turno: "T3" }, "Adami": { status: "A", turno: "T3" }, "Jose Luis": { status: "A", turno: "T3" }, "Juan Bautista": { status: "A", turno: "T3" }, "Oziel": { status: "A", turno: "T3" } },
                        
                    ]
                }
            };
            
            const technicians = {
                "Obed": { startDate: "2025-01-01", endDate: null },
                "Nestor": { startDate: "2025-01-01", endDate: null },
                "Antonia": { startDate: "2025-01-01", endDate: null },
                "Luis Z": { startDate: "2025-01-01", endDate: null },
                "Daniel": { startDate: "2025-09-08", endDate: null },
                "Carlos": { startDate: "2025-01-01", endDate: null },
                "Jorge": { startDate: "2025-01-01", endDate: null },
                "Gabriel":{ startDate: "2025-01-01", endDate: null },
                "Juan Pedro": { startDate: "2025-01-01", endDate: null },
                "Angel": { startDate: "2025-01-01", endDate: null },
                "Francisco": { startDate: "2025-01-01", endDate: null },
                "Adami": { startDate: "2025-01-01", endDate: null },
                "Jose Luis": { startDate: "2025-01-01", endDate: null },
                "Juan Bautista": { startDate: "2025-01-01", endDate: null },
                "Oziel": { startDate: "2025-01-01", endDate: null },
            };

            const statusMap = {
                A: { label: "Asistió", color: "rgb(74, 222, 128)", bgColor: "rgba(74, 222, 128, 0.2)" },
                F: { label: "Faltó", color: "rgb(248, 113, 113)", bgColor: "rgba(248, 113, 113, 0.2)" },
                DL: { label: "Descanso Laborado", color: "rgb(96, 165, 250)", bgColor: "rgba(96, 165, 250, 0.2)" },
                D: { label: "Descansó", color: "rgb(167, 139, 250)", bgColor: "rgba(167, 139, 250, 0.2)" },
                V: { label: "Vacaciones", color: "rgb(251, 191, 36)", bgColor: "rgba(251, 191, 36, 0.2)" }
            };

            const yearFilter = document.getElementById('year-filter');
            const monthFilter = document.getElementById('month-filter');
            const shiftFilter = document.getElementById('shift-filter');

            let techSummaryChart, dailyTrendChart;
            
            function populateYears() {
                yearFilter.innerHTML = '';
                const years = Object.keys(attendanceData).sort().reverse();
                years.forEach(year => {
                    const option = document.createElement('option');
                    option.value = year;
                    option.textContent = year;
                    yearFilter.appendChild(option);
                });
            }

            function populateMonths() {
                monthFilter.innerHTML = '';
                const selectedYear = yearFilter.value;
                const months = [
                    { value: "1", name: "Enero" }, { value: "2", name: "Febrero" }, { value: "3", name: "Marzo" },
                    { value: "4", name: "Abril" }, { value: "5", name: "Mayo" }, { value: "6", name: "Junio" },
                    { value: "7", name: "Julio" }, { value: "8", name: "Agosto" }, { value: "9", name: "Septiembre" },
                    { value: "10", name: "Octubre" }, { value: "11", name: "Noviembre" }, { value: "12", name: "Diciembre" }
                ];
                months.forEach(month => {
                    if (attendanceData[selectedYear] && attendanceData[selectedYear][month.value]) {
                        const option = document.createElement('option');
                        option.value = month.value;
                        option.textContent = month.name;
                        monthFilter.appendChild(option);
                    }
                });
            }
            
            function populateShifts() {
                shiftFilter.innerHTML = `<option value="Todos">Todos los turnos</option>`;
                const selectedYear = yearFilter.value;
                const selectedMonth = monthFilter.value;
                const monthlyData = attendanceData[selectedYear]?.[selectedMonth] || [];
                const allShifts = monthlyData.flatMap(day => Object.keys(day).filter(key => key !== 'day').map(tech => day[tech].turno)).filter(Boolean);
                const uniqueShifts = [...new Set(allShifts)].sort();

                uniqueShifts.forEach(shift => {
                    const option = document.createElement('option');
                    option.value = shift;
                    option.textContent = shift;
                    shiftFilter.appendChild(option);
                });
            }

            function isTechnicianActive(techName, day, month, year) {
                const tech = technicians[techName];
                if (!tech || !tech.startDate) return false;
                
                const techStartDate = new Date(tech.startDate + 'T00:00:00');
                const techEndDate = tech.endDate ? new Date(tech.endDate + 'T23:59:59') : null;
                const currentDate = new Date(year, month - 1, day);

                const isAfterStart = currentDate >= techStartDate;
                const isBeforeEnd = techEndDate === null || currentDate <= techEndDate;

                return isAfterStart && isBeforeEnd;
            }

            function updateDashboard() {
                const year = yearFilter.value;
                const month = monthFilter.value;
                const shift = shiftFilter.value;
                
                const noDataMessage = document.getElementById('no-data-message');
                const mainDashboard = document.querySelector('.container.mx-auto');
                
                let monthlyData = attendanceData[year]?.[month] || [];
                
                if (monthlyData.length === 0) {
                    mainDashboard.classList.add('hidden');
                    noDataMessage.classList.remove('hidden');
                    return;
                } else {
                    mainDashboard.classList.remove('hidden');
                    noDataMessage.classList.add('hidden');
                }
                
                const allTechnicians = Object.keys(technicians);
                let filteredTechnicians = allTechnicians.filter(tech => {
                    if (shift === "Todos") return true;
                    // Check if the technician has the selected shift for any day in the month
                    return monthlyData.some(day => day[tech]?.turno === shift);
                });

                if (filteredTechnicians.length === 0) {
                     mainDashboard.classList.add('hidden');
                     noDataMessage.classList.remove('hidden');
                     noDataMessage.textContent = `No hay datos para el turno "${shift}" en este mes.`;
                     return;
                }
                
                updateKPIs(monthlyData, filteredTechnicians, year, month);
                updateTechSummaryChart(monthlyData, filteredTechnicians, year, month);
                updateDailyTrendChart(monthlyData, filteredTechnicians, year, month);
                updateDataTable(monthlyData, allTechnicians);
            }

            function updateKPIs(data, activeTechnicians, year, month) {
                const kpiContainer = document.getElementById('kpi-container');
                let totalAttendance = 0;
                let totalAbsence = 0;
                let totalVacation = 0;
                let totalRest = 0;
                let techAbsences = {};
                
                activeTechnicians.forEach(t => techAbsences[t] = 0);
                
                let totalDaysForRate = 0;
                
                data.forEach(day => {
                    const currentDay = day.day;
                    activeTechnicians.forEach(tech => {
                        const status = day[tech]?.status;
                        if (isTechnicianActive(tech, currentDay, month, year)) {
                            // Only count days of 'A' or 'F' as days programados for the attendance rate
                            if (status === 'A' || status === 'F') {
                                totalDaysForRate++;
                            }
                            if (status === 'A') totalAttendance++;
                            if (status === 'F') {
                                totalAbsence++;
                                techAbsences[tech]++;
                            }
                            if (status === 'V') totalVacation++;
                            if (status === 'D') totalRest++;
                        }
                    });
                });

                const mostAbsences = Object.entries(techAbsences).sort((a, b) => b[1] - a[1]);
                const techWithMostAbsences = totalAbsence > 0 ? mostAbsences[0][0] : "N/A";
                const attendanceRate = totalDaysForRate > 0 ? ((totalAttendance / totalDaysForRate) * 100).toFixed(1) : 0;
                
                const kpis = [
                    { title: "Tasa de Asistencia", value: `${attendanceRate}%`, desc: `Del total de días programados.` },
                    { title: "Total de Faltas", value: totalAbsence, desc: `En el mes seleccionado.` },
                    { title: "Total de Vacaciones", value: totalVacation, desc: `En el mes seleccionado.` },
                    { title: "Técnico con más Faltas", value: techWithMostAbsences, desc: "Requiere atención." },
                    { title: "Días de Descanso", value: totalRest, desc: "Total de días de descanso." }
                ];

                kpiContainer.innerHTML = kpis.map(kpi => `
                    <div class="bg-white p-6 rounded-lg shadow-md">
                        <h4 class="text-slate-500 text-sm font-medium">${kpi.title}</h4>
                        <p class="text-3xl font-bold text-slate-900 mt-1">${kpi.value}</p>
                        <p class="text-xs text-slate-500 mt-2">${kpi.desc}</p>
                    </div>
                `).join('');
            }

            function updateTechSummaryChart(data, activeTechnicians, year, month) {
                const ctx = document.getElementById('techSummaryChart').getContext('2d');
                const summary = {};
                
                activeTechnicians.forEach(tech => {
                    summary[tech] = { A: 0, F: 0, DL: 0, D: 0, V: 0 };
                });

                data.forEach(day => {
                    const currentDay = day.day;
                    activeTechnicians.forEach(tech => {
                        if (isTechnicianActive(tech, currentDay, month, year)) {
                            const status = day[tech]?.status;
                            if (status) summary[tech][status]++;
                        }
                    });
                });
                
                const datasets = Object.keys(statusMap).map(status => {
                    return {
                        label: statusMap[status].label,
                        data: activeTechnicians.map(tech => summary[tech]?.[status] || 0),
                        backgroundColor: statusMap[status].color,
                        borderColor: statusMap[status].color,
                        borderWidth: 1
                    }
                });

                if (techSummaryChart) {
                    techSummaryChart.data.labels = activeTechnicians;
                    techSummaryChart.data.datasets = datasets;
                    techSummaryChart.update();
                } else {
                    techSummaryChart = new Chart(ctx, {
                        type: 'bar',
                        data: {
                            labels: activeTechnicians,
                            datasets: datasets
                        },
                        options: {
                            responsive: true,
                            maintainAspectRatio: false,
                            scales: {
                                y: {
                                    beginAtZero: true,
                                    ticks: {
                                        stepSize: 1
                                    }
                                }
                            },
                            plugins: {
                                legend: {
                                    position: 'top',
                                },
                                title: {
                                    display: false
                                }
                            }
                        }
                    });
                }
            }

            function updateDailyTrendChart(data, activeTechnicians, year, month) {
                const ctx = document.getElementById('dailyTrendChart').getContext('2d');
                const labels = data.map(d => d.day);
                const dailyCounts = {};
                Object.keys(statusMap).forEach(status => dailyCounts[status] = []);
                
                data.forEach(dayData => {
                    const currentDay = dayData.day;
                    const counts = { A: 0, F: 0, DL: 0, D: 0, V: 0 };
                    activeTechnicians.forEach(tech => {
                        if(isTechnicianActive(tech, currentDay, month, year) && dayData[tech]?.status) {
                            counts[dayData[tech].status]++;
                        }
                    });
                    Object.keys(statusMap).forEach(status => dailyCounts[status].push(counts[status]));
                });
                
                const datasets = Object.keys(statusMap).map(status => ({
                    label: statusMap[status].label,
                    data: dailyCounts[status],
                    borderColor: statusMap[status].color,
                    backgroundColor: statusMap[status].bgColor,
                    fill: false,
                    tension: 0.1
                }));

                if (dailyTrendChart) {
                    dailyTrendChart.data.labels = labels;
                    dailyTrendChart.data.datasets = datasets;
                    dailyTrendChart.update();
                } else {
                    dailyTrendChart = new Chart(ctx, {
                        type: 'line',
                        data: {
                            labels: labels,
                            datasets: datasets
                        },
                        options: {
                            responsive: true,
                            maintainAspectRatio: false,
                            scales: {
                                y: {
                                    beginAtZero: true,
                                    ticks: {
                                        stepSize: 1
                                    }
                                }
                            },
                            plugins: {
                                legend: {
                                    position: 'top',
                                }
                            }
                        }
                    });
                }
            }

            function updateDataTable(data, activeTechnicians) {
                const tableHead = document.getElementById('data-table-head');
                const tableBody = document.getElementById('data-table-body');
                const shiftFilterValue = shiftFilter.value;
                
                const allTechnicians = Object.keys(technicians);

                let headerHtml = '<tr><th scope="col" class="px-6 py-3">Día</th>';
                allTechnicians.forEach(tech => {
                    headerHtml += `<th scope="col" class="px-6 py-3">${tech}</th>`;
                });
                headerHtml += '</tr>';
                tableHead.innerHTML = headerHtml;

                let bodyHtml = '';
                let hasDataForShift = false;
                data.forEach(day => {
                    let rowHtml = '<tr class="bg-white border-b">';
                    let rowHasShift = false;
                    
                    const shiftTechnicians = allTechnicians.filter(tech => day[tech]?.turno === shiftFilterValue);
                    if (shiftFilterValue === "Todos" || shiftTechnicians.length > 0) {
                        rowHasShift = true;
                    }

                    if (rowHasShift) {
                        hasDataForShift = true;
                        rowHtml += `<td class="px-6 py-4 font-medium text-slate-900 whitespace-nowrap">${day.day}</td>`;
                        allTechnicians.forEach(tech => {
                            let cellContent = '-';
                            if (shiftFilterValue === "Todos" || day[tech]?.turno === shiftFilterValue) {
                                cellContent = day[tech]?.status || '-';
                            }
                            const statusInfo = statusMap[cellContent] || {label: ''};
                            rowHtml += `<td class="px-6 py-4" title="${statusInfo.label}">${cellContent}</td>`;
                        });
                        rowHtml += '</tr>';
                        bodyHtml += rowHtml;
                    }
                });
                
                if (!hasDataForShift) {
                     document.getElementById('no-data-message').classList.remove('hidden');
                } else {
                     document.getElementById('no-data-message').classList.add('hidden');
                }
                
                tableBody.innerHTML = bodyHtml;
            }

            populateYears();
            populateMonths();
            populateShifts();
            updateDashboard();

            yearFilter.addEventListener('change', () => {
                populateMonths();
                populateShifts();
                updateDashboard();
            });

            monthFilter.addEventListener('change', () => {
                populateShifts();
                updateDashboard();
            });

            shiftFilter.addEventListener('change', updateDashboard);
        });
    </script>
</body>
</html>
