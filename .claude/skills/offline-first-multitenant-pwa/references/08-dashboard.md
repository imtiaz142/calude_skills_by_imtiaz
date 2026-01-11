# Dashboard & Reporting

## Chart Libraries Comparison

| Library | Best For | Bundle Size | Offline |
|---------|----------|-------------|---------|
| **Recharts** | React apps, simple charts | 140KB | Yes |
| **Chart.js** | General purpose | 65KB | Yes |
| **Visx** | Custom visualizations | Modular | Yes |
| **Tremor** | Dashboard components | Uses Recharts | Yes |
| **Apache ECharts** | Complex visualizations | 300KB+ | Yes |

## Dashboard Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     DASHBOARD LAYER                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                   Data Aggregation                       │   │
│  │  • Real-time from IndexedDB  • Cached server aggregates │   │
│  └─────────────────────────────────────────────────────────┘   │
│                            ↓                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                  Chart Components                        │   │
│  │  • Bar  • Line  • Pie  • Area  • KPI Cards              │   │
│  └─────────────────────────────────────────────────────────┘   │
│                            ↓                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    Export Layer                          │   │
│  │  • CSV  • Excel (XLSX)  • PDF  • Print                  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Real-Time Data Hook

```typescript
// src/hooks/useDashboardData.ts
import { useLiveQuery } from "dexie-react-hooks";
import { db } from "@/lib/db";
import { useMemo } from "react";

interface DashboardFilters {
  dateRange: { start: Date; end: Date };
  entityType?: string;
  groupBy?: "day" | "week" | "month";
}

export function useDashboardData(tenantId: string, filters: DashboardFilters) {
  const rawData = useLiveQuery(
    async () => {
      const query = db.data
        .where("[tenantId+type]")
        .equals([tenantId, filters.entityType || "sale"])
        .and(
          (record) =>
            record.createdAt >= filters.dateRange.start.getTime() &&
            record.createdAt <= filters.dateRange.end.getTime() &&
            !record.deletedAt
        );

      return query.toArray();
    },
    [tenantId, filters.dateRange, filters.entityType],
    []
  );

  const aggregatedData = useMemo(() => {
    if (!rawData.length) return null;

    return aggregateByPeriod(rawData, filters.groupBy || "day");
  }, [rawData, filters.groupBy]);

  const summary = useMemo(() => {
    if (!rawData.length)
      return { total: 0, count: 0, average: 0, growth: 0 };

    const total = rawData.reduce(
      (sum, r) => sum + (Number(r.data.amount) || 0),
      0
    );
    const count = rawData.length;

    return {
      total,
      count,
      average: total / count,
      growth: calculateGrowth(rawData),
    };
  }, [rawData]);

  return {
    rawData,
    aggregatedData,
    summary,
    isLoading: rawData === undefined,
  };
}

function aggregateByPeriod(
  data: DataRecord[],
  period: "day" | "week" | "month"
): AggregatedPoint[] {
  const groups = new Map<string, number[]>();

  for (const record of data) {
    const key = getGroupKey(record.createdAt, period);
    if (!groups.has(key)) {
      groups.set(key, []);
    }
    groups.get(key)!.push(Number(record.data.amount) || 0);
  }

  return Array.from(groups.entries())
    .map(([date, values]) => ({
      date,
      total: values.reduce((a, b) => a + b, 0),
      count: values.length,
      average: values.reduce((a, b) => a + b, 0) / values.length,
    }))
    .sort((a, b) => a.date.localeCompare(b.date));
}

function getGroupKey(timestamp: number, period: string): string {
  const date = new Date(timestamp);
  switch (period) {
    case "day":
      return date.toISOString().split("T")[0];
    case "week":
      const weekStart = new Date(date);
      weekStart.setDate(date.getDate() - date.getDay());
      return weekStart.toISOString().split("T")[0];
    case "month":
      return `${date.getFullYear()}-${String(date.getMonth() + 1).padStart(2, "0")}`;
    default:
      return date.toISOString().split("T")[0];
  }
}

function calculateGrowth(data: DataRecord[]): number {
  if (data.length < 2) return 0;

  const sorted = [...data].sort((a, b) => a.createdAt - b.createdAt);
  const midpoint = Math.floor(sorted.length / 2);

  const firstHalf = sorted.slice(0, midpoint);
  const secondHalf = sorted.slice(midpoint);

  const firstTotal = firstHalf.reduce(
    (sum, r) => sum + (Number(r.data.amount) || 0),
    0
  );
  const secondTotal = secondHalf.reduce(
    (sum, r) => sum + (Number(r.data.amount) || 0),
    0
  );

  if (firstTotal === 0) return 0;
  return ((secondTotal - firstTotal) / firstTotal) * 100;
}

interface AggregatedPoint {
  date: string;
  total: number;
  count: number;
  average: number;
}
```

## Chart Components

### KPI Card

```tsx
// src/components/dashboard/KPICard.tsx
interface KPICardProps {
  title: string;
  value: number | string;
  change?: number;
  format?: "currency" | "number" | "percent";
  icon?: React.ReactNode;
}

export function KPICard({
  title,
  value,
  change,
  format = "number",
  icon,
}: KPICardProps) {
  const formattedValue = formatValue(value, format);
  const isPositive = change && change > 0;
  const isNegative = change && change < 0;

  return (
    <div className="bg-white rounded-lg shadow p-6">
      <div className="flex items-center justify-between">
        <span className="text-gray-500 text-sm font-medium">{title}</span>
        {icon && <span className="text-gray-400">{icon}</span>}
      </div>
      <div className="mt-2">
        <span className="text-3xl font-bold text-gray-900">
          {formattedValue}
        </span>
        {change !== undefined && (
          <span
            className={`ml-2 text-sm font-medium ${
              isPositive
                ? "text-green-600"
                : isNegative
                  ? "text-red-600"
                  : "text-gray-500"
            }`}
          >
            {isPositive ? "+" : ""}
            {change.toFixed(1)}%
          </span>
        )}
      </div>
    </div>
  );
}

function formatValue(
  value: number | string,
  format: "currency" | "number" | "percent"
): string {
  if (typeof value === "string") return value;

  switch (format) {
    case "currency":
      return new Intl.NumberFormat("en-US", {
        style: "currency",
        currency: "USD",
      }).format(value);
    case "percent":
      return `${value.toFixed(1)}%`;
    default:
      return new Intl.NumberFormat("en-US").format(value);
  }
}
```

### Line Chart with Recharts

```tsx
// src/components/dashboard/SalesChart.tsx
"use client";

import {
  LineChart,
  Line,
  XAxis,
  YAxis,
  CartesianGrid,
  Tooltip,
  ResponsiveContainer,
  Legend,
} from "recharts";

interface SalesChartProps {
  data: {
    date: string;
    total: number;
    count: number;
  }[];
  showCount?: boolean;
}

export function SalesChart({ data, showCount = false }: SalesChartProps) {
  return (
    <div className="bg-white rounded-lg shadow p-6">
      <h3 className="text-lg font-medium mb-4">Sales Overview</h3>
      <div className="h-80">
        <ResponsiveContainer width="100%" height="100%">
          <LineChart data={data}>
            <CartesianGrid strokeDasharray="3 3" />
            <XAxis
              dataKey="date"
              tickFormatter={(value) => {
                const date = new Date(value);
                return date.toLocaleDateString("en-US", {
                  month: "short",
                  day: "numeric",
                });
              }}
            />
            <YAxis
              yAxisId="left"
              tickFormatter={(value) =>
                new Intl.NumberFormat("en-US", {
                  notation: "compact",
                  style: "currency",
                  currency: "USD",
                }).format(value)
              }
            />
            {showCount && (
              <YAxis
                yAxisId="right"
                orientation="right"
                tickFormatter={(value) =>
                  new Intl.NumberFormat("en-US", { notation: "compact" }).format(
                    value
                  )
                }
              />
            )}
            <Tooltip
              formatter={(value: number, name: string) => [
                name === "total"
                  ? new Intl.NumberFormat("en-US", {
                      style: "currency",
                      currency: "USD",
                    }).format(value)
                  : value,
                name === "total" ? "Revenue" : "Transactions",
              ]}
            />
            <Legend />
            <Line
              yAxisId="left"
              type="monotone"
              dataKey="total"
              stroke="#3b82f6"
              strokeWidth={2}
              dot={false}
              name="Revenue"
            />
            {showCount && (
              <Line
                yAxisId="right"
                type="monotone"
                dataKey="count"
                stroke="#10b981"
                strokeWidth={2}
                dot={false}
                name="Transactions"
              />
            )}
          </LineChart>
        </ResponsiveContainer>
      </div>
    </div>
  );
}
```

## Data Export

### CSV Export

```typescript
// src/lib/export/csv.ts
export function exportToCSV<T extends Record<string, unknown>>(
  data: T[],
  filename: string
): void {
  if (data.length === 0) return;

  const headers = Object.keys(data[0]);
  const csvContent = [
    headers.join(","),
    ...data.map((row) =>
      headers
        .map((header) => {
          const value = row[header];
          // Escape quotes and wrap in quotes if contains comma
          const stringValue = String(value ?? "");
          if (stringValue.includes(",") || stringValue.includes('"')) {
            return `"${stringValue.replace(/"/g, '""')}"`;
          }
          return stringValue;
        })
        .join(",")
    ),
  ].join("\n");

  downloadFile(csvContent, filename, "text/csv");
}

function downloadFile(content: string, filename: string, type: string): void {
  const blob = new Blob([content], { type });
  const url = URL.createObjectURL(blob);
  const link = document.createElement("a");
  link.href = url;
  link.download = filename;
  document.body.appendChild(link);
  link.click();
  document.body.removeChild(link);
  URL.revokeObjectURL(url);
}
```

### Excel Export

```typescript
// src/lib/export/excel.ts
import * as XLSX from "xlsx";

export function exportToExcel<T extends Record<string, unknown>>(
  data: T[],
  filename: string,
  sheetName = "Data"
): void {
  const worksheet = XLSX.utils.json_to_sheet(data);

  // Auto-size columns
  const colWidths = Object.keys(data[0] || {}).map((key) => ({
    wch: Math.max(
      key.length,
      ...data.map((row) => String(row[key] ?? "").length)
    ),
  }));
  worksheet["!cols"] = colWidths;

  const workbook = XLSX.utils.book_new();
  XLSX.utils.book_append_sheet(workbook, worksheet, sheetName);

  XLSX.writeFile(workbook, `${filename}.xlsx`);
}

export function exportMultipleSheets(
  sheets: { name: string; data: Record<string, unknown>[] }[],
  filename: string
): void {
  const workbook = XLSX.utils.book_new();

  for (const sheet of sheets) {
    const worksheet = XLSX.utils.json_to_sheet(sheet.data);
    XLSX.utils.book_append_sheet(workbook, worksheet, sheet.name);
  }

  XLSX.writeFile(workbook, `${filename}.xlsx`);
}
```

### PDF Export

```typescript
// src/lib/export/pdf.ts
import jsPDF from "jspdf";
import autoTable from "jspdf-autotable";

interface PDFExportOptions {
  title: string;
  subtitle?: string;
  columns: { header: string; dataKey: string }[];
  data: Record<string, unknown>[];
  orientation?: "portrait" | "landscape";
}

export function exportToPDF(options: PDFExportOptions): void {
  const { title, subtitle, columns, data, orientation = "portrait" } = options;

  const doc = new jsPDF({ orientation });

  // Title
  doc.setFontSize(20);
  doc.text(title, 14, 22);

  // Subtitle
  if (subtitle) {
    doc.setFontSize(12);
    doc.setTextColor(100);
    doc.text(subtitle, 14, 30);
  }

  // Table
  autoTable(doc, {
    startY: subtitle ? 35 : 28,
    head: [columns.map((col) => col.header)],
    body: data.map((row) => columns.map((col) => String(row[col.dataKey] ?? ""))),
    styles: { fontSize: 9 },
    headStyles: { fillColor: [59, 130, 246] },
  });

  // Footer
  const pageCount = doc.getNumberOfPages();
  for (let i = 1; i <= pageCount; i++) {
    doc.setPage(i);
    doc.setFontSize(8);
    doc.setTextColor(150);
    doc.text(
      `Page ${i} of ${pageCount} | Generated ${new Date().toLocaleString()}`,
      14,
      doc.internal.pageSize.height - 10
    );
  }

  doc.save(`${title.toLowerCase().replace(/\s+/g, "-")}.pdf`);
}
```

## Advanced Search & Filtering

```typescript
// src/hooks/useDataSearch.ts
import { useState, useMemo, useCallback } from "react";
import Fuse from "fuse.js";

interface SearchOptions<T> {
  data: T[];
  searchKeys: (keyof T)[];
  filterFn?: (item: T, filters: Record<string, unknown>) => boolean;
}

export function useDataSearch<T>({
  data,
  searchKeys,
  filterFn,
}: SearchOptions<T>) {
  const [searchQuery, setSearchQuery] = useState("");
  const [filters, setFilters] = useState<Record<string, unknown>>({});
  const [sortConfig, setSortConfig] = useState<{
    key: keyof T;
    direction: "asc" | "desc";
  } | null>(null);

  // Initialize Fuse.js for fuzzy search
  const fuse = useMemo(
    () =>
      new Fuse(data, {
        keys: searchKeys as string[],
        threshold: 0.3,
        ignoreLocation: true,
      }),
    [data, searchKeys]
  );

  // Apply search
  const searchedData = useMemo(() => {
    if (!searchQuery.trim()) return data;
    return fuse.search(searchQuery).map((result) => result.item);
  }, [data, searchQuery, fuse]);

  // Apply filters
  const filteredData = useMemo(() => {
    if (!filterFn || Object.keys(filters).length === 0) return searchedData;
    return searchedData.filter((item) => filterFn(item, filters));
  }, [searchedData, filters, filterFn]);

  // Apply sorting
  const sortedData = useMemo(() => {
    if (!sortConfig) return filteredData;

    return [...filteredData].sort((a, b) => {
      const aVal = a[sortConfig.key];
      const bVal = b[sortConfig.key];

      if (aVal === bVal) return 0;

      const comparison = aVal < bVal ? -1 : 1;
      return sortConfig.direction === "asc" ? comparison : -comparison;
    });
  }, [filteredData, sortConfig]);

  const sort = useCallback((key: keyof T) => {
    setSortConfig((current) => {
      if (current?.key === key) {
        return current.direction === "asc"
          ? { key, direction: "desc" }
          : null;
      }
      return { key, direction: "asc" };
    });
  }, []);

  return {
    results: sortedData,
    searchQuery,
    setSearchQuery,
    filters,
    setFilters,
    sortConfig,
    sort,
    totalCount: data.length,
    filteredCount: sortedData.length,
  };
}
```

## Activity Monitoring

```tsx
// src/components/dashboard/ActivityFeed.tsx
"use client";

import { useLiveQuery } from "dexie-react-hooks";
import { db } from "@/lib/db";
import { formatDistanceToNow } from "date-fns";

export function ActivityFeed({ tenantId }: { tenantId: string }) {
  const activities = useLiveQuery(
    () =>
      db.auditLogs
        .where("tenantId")
        .equals(tenantId)
        .reverse()
        .limit(50)
        .toArray(),
    [tenantId],
    []
  );

  return (
    <div className="bg-white rounded-lg shadow p-6">
      <h3 className="text-lg font-medium mb-4">Recent Activity</h3>
      <div className="space-y-4 max-h-96 overflow-y-auto">
        {activities.map((activity) => (
          <div
            key={activity.id}
            className="flex items-start gap-3 pb-3 border-b last:border-0"
          >
            <div
              className={`w-2 h-2 rounded-full mt-2 ${getActivityColor(activity.action)}`}
            />
            <div className="flex-1 min-w-0">
              <p className="text-sm text-gray-900">
                <span className="font-medium">{activity.action}</span>
                {" on "}
                <span className="text-gray-600">{activity.entity}</span>
              </p>
              <p className="text-xs text-gray-500 mt-1">
                {formatDistanceToNow(activity.timestamp, { addSuffix: true })}
              </p>
            </div>
          </div>
        ))}
      </div>
    </div>
  );
}

function getActivityColor(action: string): string {
  switch (action.toLowerCase()) {
    case "create":
      return "bg-green-500";
    case "update":
      return "bg-blue-500";
    case "delete":
      return "bg-red-500";
    case "login":
      return "bg-purple-500";
    default:
      return "bg-gray-500";
  }
}
```

## Best Practices

1. **Use live queries** - Dexie's `useLiveQuery` for real-time updates
2. **Aggregate locally** - Reduce server calls, work offline
3. **Cache server aggregates** - For complex historical data
4. **Lazy load charts** - Use dynamic imports for chart libraries
5. **Virtualize long lists** - Use react-virtual for large datasets
6. **Debounce search** - Prevent excessive filtering operations
7. **Export in chunks** - For large datasets, stream to file
8. **Show loading states** - Skeleton components during data fetch
