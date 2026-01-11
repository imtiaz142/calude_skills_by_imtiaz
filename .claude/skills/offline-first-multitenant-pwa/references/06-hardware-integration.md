# Hardware Integration (Bluetooth & Peripherals)

## Web Bluetooth API Overview

The Web Bluetooth API allows web applications to communicate with Bluetooth Low Energy (BLE) devices.

### Browser Support

| Browser | Support |
|---------|---------|
| Chrome (Desktop) | Full |
| Chrome (Android) | Full |
| Edge | Full |
| Safari | Partial (macOS 12+) |
| Firefox | Not supported |

### Basic Connection Flow

```typescript
// src/lib/bluetooth/core.ts
export async function checkBluetoothSupport(): Promise<{
  supported: boolean;
  available: boolean;
  reason?: string;
}> {
  if (!navigator.bluetooth) {
    return {
      supported: false,
      available: false,
      reason: "Web Bluetooth API not supported in this browser",
    };
  }

  try {
    const available = await navigator.bluetooth.getAvailability();
    return { supported: true, available };
  } catch {
    return {
      supported: true,
      available: false,
      reason: "Bluetooth not available on this device",
    };
  }
}
```

## Thermal Printer Integration

### Printer Service Class

```typescript
// src/lib/bluetooth/thermal-printer.ts
const PRINTER_SERVICE_UUID = "000018f0-0000-1000-8000-00805f9b34fb";
const PRINTER_CHAR_UUID = "00002af1-0000-1000-8000-00805f9b34fb";

interface PrinterStatus {
  connected: boolean;
  deviceName: string | null;
  batteryLevel?: number;
  paperStatus?: "ok" | "low" | "out";
}

export class ThermalPrinter {
  private device: BluetoothDevice | null = null;
  private characteristic: BluetoothRemoteGATTCharacteristic | null = null;
  private status: PrinterStatus = {
    connected: false,
    deviceName: null,
  };

  async connect(): Promise<boolean> {
    try {
      // Request device
      this.device = await navigator.bluetooth.requestDevice({
        filters: [
          { services: [PRINTER_SERVICE_UUID] },
          { namePrefix: "Printer" },
          { namePrefix: "POS" },
          { namePrefix: "MPT" },
        ],
        optionalServices: ["battery_service"],
      });

      // Set up disconnect handler
      this.device.addEventListener("gattserverdisconnected", () => {
        this.handleDisconnect();
      });

      // Connect to GATT server
      const server = await this.device.gatt?.connect();
      if (!server) throw new Error("Failed to connect to GATT server");

      // Get printer service
      const service = await server.getPrimaryService(PRINTER_SERVICE_UUID);
      this.characteristic = await service.getCharacteristic(PRINTER_CHAR_UUID);

      this.status = {
        connected: true,
        deviceName: this.device.name || "Unknown Printer",
      };

      // Try to get battery level
      try {
        const batteryService = await server.getPrimaryService("battery_service");
        const batteryChar = await batteryService.getCharacteristic("battery_level");
        const value = await batteryChar.readValue();
        this.status.batteryLevel = value.getUint8(0);
      } catch {
        // Battery service not available
      }

      return true;
    } catch (error) {
      console.error("Printer connection failed:", error);
      return false;
    }
  }

  async disconnect(): Promise<void> {
    if (this.device?.gatt?.connected) {
      this.device.gatt.disconnect();
    }
    this.handleDisconnect();
  }

  private handleDisconnect(): void {
    this.device = null;
    this.characteristic = null;
    this.status = { connected: false, deviceName: null };
  }

  getStatus(): PrinterStatus {
    return { ...this.status };
  }

  async print(data: Uint8Array): Promise<boolean> {
    if (!this.characteristic) {
      throw new Error("Printer not connected");
    }

    try {
      // Send data in chunks (BLE has packet size limits)
      const chunkSize = 100; // Most printers accept 100-500 bytes
      for (let i = 0; i < data.length; i += chunkSize) {
        const chunk = data.slice(i, i + chunkSize);
        await this.characteristic.writeValueWithResponse(chunk);
        // Small delay between chunks
        await new Promise((resolve) => setTimeout(resolve, 50));
      }
      return true;
    } catch (error) {
      console.error("Print failed:", error);
      return false;
    }
  }
}
```

### ESC/POS Command Builder

```typescript
// src/lib/bluetooth/escpos-builder.ts
export class ESCPOSBuilder {
  private buffer: number[] = [];

  // ESC/POS Commands
  private static readonly INIT = [0x1b, 0x40];
  private static readonly CUT = [0x1d, 0x56, 0x00];
  private static readonly FEED_LINE = [0x0a];
  private static readonly ALIGN_LEFT = [0x1b, 0x61, 0x00];
  private static readonly ALIGN_CENTER = [0x1b, 0x61, 0x01];
  private static readonly ALIGN_RIGHT = [0x1b, 0x61, 0x02];
  private static readonly BOLD_ON = [0x1b, 0x45, 0x01];
  private static readonly BOLD_OFF = [0x1b, 0x45, 0x00];
  private static readonly DOUBLE_HEIGHT = [0x1b, 0x21, 0x10];
  private static readonly DOUBLE_WIDTH = [0x1b, 0x21, 0x20];
  private static readonly NORMAL_SIZE = [0x1b, 0x21, 0x00];

  constructor() {
    this.init();
  }

  init(): this {
    this.buffer.push(...ESCPOSBuilder.INIT);
    return this;
  }

  text(content: string): this {
    const encoder = new TextEncoder();
    this.buffer.push(...encoder.encode(content));
    return this;
  }

  newLine(count = 1): this {
    for (let i = 0; i < count; i++) {
      this.buffer.push(...ESCPOSBuilder.FEED_LINE);
    }
    return this;
  }

  alignLeft(): this {
    this.buffer.push(...ESCPOSBuilder.ALIGN_LEFT);
    return this;
  }

  alignCenter(): this {
    this.buffer.push(...ESCPOSBuilder.ALIGN_CENTER);
    return this;
  }

  alignRight(): this {
    this.buffer.push(...ESCPOSBuilder.ALIGN_RIGHT);
    return this;
  }

  bold(on = true): this {
    this.buffer.push(...(on ? ESCPOSBuilder.BOLD_ON : ESCPOSBuilder.BOLD_OFF));
    return this;
  }

  doubleHeight(): this {
    this.buffer.push(...ESCPOSBuilder.DOUBLE_HEIGHT);
    return this;
  }

  doubleWidth(): this {
    this.buffer.push(...ESCPOSBuilder.DOUBLE_WIDTH);
    return this;
  }

  normalSize(): this {
    this.buffer.push(...ESCPOSBuilder.NORMAL_SIZE);
    return this;
  }

  line(char = "-", length = 32): this {
    this.text(char.repeat(length));
    return this.newLine();
  }

  cut(): this {
    this.newLine(3);
    this.buffer.push(...ESCPOSBuilder.CUT);
    return this;
  }

  build(): Uint8Array {
    return new Uint8Array(this.buffer);
  }

  // Receipt builders
  static buildReceipt(data: ReceiptData): Uint8Array {
    const builder = new ESCPOSBuilder();

    // Header
    builder
      .alignCenter()
      .bold()
      .doubleHeight()
      .text(data.storeName)
      .newLine()
      .normalSize()
      .bold(false)
      .text(data.storeAddress)
      .newLine(2);

    // Receipt info
    builder
      .alignLeft()
      .text(`Receipt: ${data.receiptNumber}`)
      .newLine()
      .text(`Date: ${data.date}`)
      .newLine()
      .text(`Cashier: ${data.cashier}`)
      .newLine()
      .line();

    // Items
    for (const item of data.items) {
      builder
        .text(`${item.name}`)
        .newLine()
        .text(`  ${item.quantity} x ${item.price.toFixed(2)}`)
        .alignRight()
        .text(`${item.total.toFixed(2)}`)
        .alignLeft()
        .newLine();
    }

    builder.line();

    // Totals
    builder
      .text(`Subtotal:`)
      .alignRight()
      .text(`${data.subtotal.toFixed(2)}`)
      .alignLeft()
      .newLine()
      .text(`Tax:`)
      .alignRight()
      .text(`${data.tax.toFixed(2)}`)
      .alignLeft()
      .newLine()
      .bold()
      .text(`TOTAL:`)
      .alignRight()
      .text(`${data.total.toFixed(2)}`)
      .alignLeft()
      .bold(false)
      .newLine(2);

    // Footer
    builder
      .alignCenter()
      .text("Thank you for your purchase!")
      .newLine()
      .text(data.footerMessage || "")
      .cut();

    return builder.build();
  }
}

interface ReceiptData {
  storeName: string;
  storeAddress: string;
  receiptNumber: string;
  date: string;
  cashier: string;
  items: {
    name: string;
    quantity: number;
    price: number;
    total: number;
  }[];
  subtotal: number;
  tax: number;
  total: number;
  footerMessage?: string;
}
```

## Print Queue for Offline Scenarios

```typescript
// src/lib/bluetooth/print-queue.ts
import { db } from "../db";

interface PrintJob {
  id: string;
  tenantId: string;
  type: "receipt" | "label" | "report";
  data: Uint8Array;
  priority: number;
  status: "pending" | "printing" | "completed" | "failed";
  retryCount: number;
  createdAt: number;
  error?: string;
}

export class PrintQueue {
  private printer: ThermalPrinter;
  private isProcessing = false;
  private tenantId: string;

  constructor(printer: ThermalPrinter, tenantId: string) {
    this.printer = printer;
    this.tenantId = tenantId;
  }

  async addJob(
    type: PrintJob["type"],
    data: Uint8Array,
    priority = 0
  ): Promise<string> {
    const job: PrintJob = {
      id: crypto.randomUUID(),
      tenantId: this.tenantId,
      type,
      data: Array.from(data) as any, // Store as array for IndexedDB
      priority,
      status: "pending",
      retryCount: 0,
      createdAt: Date.now(),
    };

    await db.table("printQueue").add(job);

    // Try to process immediately if printer is connected
    if (this.printer.getStatus().connected && !this.isProcessing) {
      this.processQueue();
    }

    return job.id;
  }

  async processQueue(): Promise<void> {
    if (this.isProcessing) return;
    if (!this.printer.getStatus().connected) return;

    this.isProcessing = true;

    try {
      while (true) {
        // Get highest priority pending job
        const jobs = await db
          .table("printQueue")
          .where({ tenantId: this.tenantId, status: "pending" })
          .sortBy("priority");

        if (jobs.length === 0) break;

        const job = jobs[jobs.length - 1]; // Highest priority

        await db.table("printQueue").update(job.id, { status: "printing" });

        try {
          const data = new Uint8Array(job.data);
          const success = await this.printer.print(data);

          if (success) {
            await db.table("printQueue").update(job.id, {
              status: "completed",
            });
          } else {
            throw new Error("Print returned false");
          }
        } catch (error) {
          const newRetryCount = job.retryCount + 1;

          if (newRetryCount >= 3) {
            await db.table("printQueue").update(job.id, {
              status: "failed",
              error: String(error),
              retryCount: newRetryCount,
            });
          } else {
            await db.table("printQueue").update(job.id, {
              status: "pending",
              retryCount: newRetryCount,
            });
            // Wait before retry
            await new Promise((r) => setTimeout(r, 1000));
          }
        }
      }
    } finally {
      this.isProcessing = false;
    }
  }

  async getPendingCount(): Promise<number> {
    return db
      .table("printQueue")
      .where({ tenantId: this.tenantId, status: "pending" })
      .count();
  }

  async clearCompleted(): Promise<void> {
    await db
      .table("printQueue")
      .where({ tenantId: this.tenantId, status: "completed" })
      .delete();
  }

  async retryFailed(): Promise<void> {
    await db
      .table("printQueue")
      .where({ tenantId: this.tenantId, status: "failed" })
      .modify({ status: "pending", retryCount: 0, error: undefined });

    this.processQueue();
  }
}
```

## React Hook for Printer

```tsx
// src/hooks/usePrinter.ts
"use client";

import { useState, useCallback, useEffect } from "react";
import { ThermalPrinter } from "@/lib/bluetooth/thermal-printer";
import { PrintQueue } from "@/lib/bluetooth/print-queue";
import { ESCPOSBuilder } from "@/lib/bluetooth/escpos-builder";
import { useAuthStore } from "@/stores/auth-store";

const printer = new ThermalPrinter();
let printQueue: PrintQueue | null = null;

export function usePrinter() {
  const { tenantId } = useAuthStore();
  const [status, setStatus] = useState(printer.getStatus());
  const [pendingJobs, setPendingJobs] = useState(0);

  useEffect(() => {
    if (tenantId) {
      printQueue = new PrintQueue(printer, tenantId);
      updatePendingCount();
    }
  }, [tenantId]);

  const updatePendingCount = async () => {
    if (printQueue) {
      const count = await printQueue.getPendingCount();
      setPendingJobs(count);
    }
  };

  const connect = useCallback(async () => {
    const success = await printer.connect();
    setStatus(printer.getStatus());

    if (success && printQueue) {
      // Process any queued jobs
      printQueue.processQueue();
    }

    return success;
  }, []);

  const disconnect = useCallback(async () => {
    await printer.disconnect();
    setStatus(printer.getStatus());
  }, []);

  const printReceipt = useCallback(
    async (receiptData: Parameters<typeof ESCPOSBuilder.buildReceipt>[0]) => {
      const data = ESCPOSBuilder.buildReceipt(receiptData);

      if (printer.getStatus().connected) {
        // Print immediately
        const success = await printer.print(data);
        return success;
      } else if (printQueue) {
        // Queue for later
        await printQueue.addJob("receipt", data, 1);
        await updatePendingCount();
        return true; // Queued successfully
      }

      return false;
    },
    []
  );

  const printRaw = useCallback(async (data: Uint8Array) => {
    if (printer.getStatus().connected) {
      return printer.print(data);
    } else if (printQueue) {
      await printQueue.addJob("receipt", data);
      await updatePendingCount();
      return true;
    }
    return false;
  }, []);

  return {
    status,
    pendingJobs,
    connect,
    disconnect,
    printReceipt,
    printRaw,
    isSupported: !!navigator.bluetooth,
  };
}
```

## Third-Party Integrations

### WhatsApp/SMS Message Queue

```typescript
// src/lib/integrations/message-queue.ts
import { db } from "../db";

interface MessageJob {
  id: string;
  tenantId: string;
  type: "whatsapp" | "sms";
  recipient: string;
  content: string;
  templateId?: string;
  variables?: Record<string, string>;
  status: "pending" | "sent" | "failed";
  retryCount: number;
  createdAt: number;
  sentAt?: number;
  error?: string;
}

export class MessageQueue {
  private tenantId: string;

  constructor(tenantId: string) {
    this.tenantId = tenantId;
  }

  async queueWhatsApp(
    recipient: string,
    templateId: string,
    variables: Record<string, string>
  ): Promise<string> {
    const job: MessageJob = {
      id: crypto.randomUUID(),
      tenantId: this.tenantId,
      type: "whatsapp",
      recipient,
      content: "",
      templateId,
      variables,
      status: "pending",
      retryCount: 0,
      createdAt: Date.now(),
    };

    await db.table("messageQueue").add(job);
    return job.id;
  }

  async queueSMS(recipient: string, content: string): Promise<string> {
    const job: MessageJob = {
      id: crypto.randomUUID(),
      tenantId: this.tenantId,
      type: "sms",
      recipient,
      content,
      status: "pending",
      retryCount: 0,
      createdAt: Date.now(),
    };

    await db.table("messageQueue").add(job);
    return job.id;
  }

  async processQueue(): Promise<void> {
    if (!navigator.onLine) return;

    const pendingJobs = await db
      .table("messageQueue")
      .where({ tenantId: this.tenantId, status: "pending" })
      .toArray();

    for (const job of pendingJobs) {
      try {
        const response = await fetch("/api/messages/send", {
          method: "POST",
          headers: {
            "Content-Type": "application/json",
            "X-Tenant-ID": this.tenantId,
          },
          body: JSON.stringify(job),
        });

        if (response.ok) {
          await db.table("messageQueue").update(job.id, {
            status: "sent",
            sentAt: Date.now(),
          });
        } else {
          throw new Error(`API error: ${response.status}`);
        }
      } catch (error) {
        const newRetryCount = job.retryCount + 1;
        await db.table("messageQueue").update(job.id, {
          status: newRetryCount >= 3 ? "failed" : "pending",
          retryCount: newRetryCount,
          error: String(error),
        });
      }
    }
  }
}
```

## Best Practices

1. **Always check support** - Bluetooth API is not universally available
2. **Handle disconnections** - Devices disconnect unexpectedly
3. **Queue for offline** - Store jobs in IndexedDB when disconnected
4. **Chunk data** - BLE has packet size limits (20-512 bytes)
5. **Add delays between chunks** - Prevents buffer overflow
6. **Test on real devices** - Simulators don't work for Bluetooth
7. **Provide fallbacks** - Alternative printing methods when Bluetooth unavailable
8. **Monitor battery** - Warn users of low printer battery
9. **Reconnect automatically** - Try to reconnect on disconnect events
