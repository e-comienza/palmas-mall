# Recordatorios de documentos — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use subagent-driven-development (recommended) or executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Panel en el admin, solo para SUPER_ADMIN, donde se registran documentos con fecha de vencimiento, se ven ordenados por urgencia y por tipo, se renuevan con una fecha nueva, y que envía un correo cuando faltan 2 meses, 1 mes, 3 semanas, 2 semanas y 1 semana.

**Architecture:** Dos tablas nuevas en Postgres (Railway): `TrackedDocument` y `DocumentReminderLog` (qué aviso ya se envió, para no repetir). La lógica de fechas y umbrales vive en un módulo puro sin dependencias (`src/lib/document-reminders.ts`), con tests. Un job (`src/lib/document-reminder-job.ts`) junta los documentos que tocan aviso, manda **un** correo resumen y registra el envío. El job se dispara desde un endpoint protegido por secreto (`/api/cron/document-reminders`) que llama un Cron Job del cPanel una vez al día, y también desde un botón "Enviar avisos ahora" del panel.

**Tech Stack:** Next.js 16 (App Router, server actions), Prisma 6 + PostgreSQL, Auth.js v5, Zod 4, nodemailer (ya existente en `src/lib/email.ts`), `node:test` corrido con `tsx` (ya es dependencia; no se instala nada nuevo).

**Spec:** No hay documento de spec aparte. El pedido original es:

> Dashboard de recordatorios de documentos en el admin. Que salga lo más pronto a vencer, por tipo, etc. Notificación por email cuando algo está a 2 meses, 1 mes, 3 semanas, 2 semanas y 1 semana de vencer. Solo visible para admins con acceso completo. Poder agregar, editar y borrar documentos. Al completar, poder ingresar una fecha nueva de vencimiento. El servidor corre en cPanel y la DB está en Railway.

## Global Constraints

- **Acceso:** toda página y toda server action de esta feature exige rol `SUPER_ADMIN` (`requireUser("SUPER_ADMIN")` / `requireActionUser("SUPER_ADMIN")`). El link del sidebar lleva `min: "SUPER_ADMIN"`.
- **Sin dependencias nuevas.** No tocar `package.json` salvo para agregar el script `test`.
- **Idioma:** todo texto de interfaz, correo, comentarios de código y mensajes de commit en español, como el resto del repo.
- **Fechas:** el vencimiento es una fecha sin hora (`@db.Date`). "Hoy" se calcula siempre en `America/Bogota`. Nunca usar `formatDateEs` / `formatDateShortEs` de `src/lib/utils.ts` para un vencimiento: usan la zona del servidor y pueden mostrar el día anterior. Usar `formatDateOnlyEs` del módulo nuevo.
- **Umbrales en días, valores exactos:** `60, 30, 21, 14, 7` (2 meses, 1 mes, 3 semanas, 2 semanas, 1 semana).
- **Nombre del modelo:** `TrackedDocument`, no `Document` (chocaría con el tipo `Document` del DOM en TypeScript).
- **Borrado:** definitivo, con confirmación. No usa la papelera (`TRASHABLE` en `src/app/admin/_actions/helpers.ts`), porque la papelera la ven los ADMIN y estos documentos no deben verlos.
- **Producción:** la app corre en cPanel sin terminal y **el CLI de Prisma no corre ahí**. La migración se aplica desde una máquina local contra la base de Railway, y el cliente de Prisma generado se sube a mano (README, sección "Deploy en cPanel", paso 6). El correo sale por el SMTP local del cPanel, así que el envío tiene que ejecutarse dentro de la app del cPanel, no en Railway.
- **Commits:** un commit por tarea, prefijo `feat:` / `test:` / `docs:`, en la rama `claude/gallant-pascal-33ard6`.

## Decisiones tomadas (cambiar aquí si el dueño del producto dice otra cosa)

| Tema | Decisión |
|---|---|
| Destinatarios del correo | Todos los usuarios `SUPER_ADMIN` activos + los correos de la variable opcional `DOCUMENT_REMINDER_EMAIL_TO` (separados por coma). |
| Tipo de documento | Texto libre con sugerencias de los tipos ya usados (`<datalist>`). No hay CRUD de tipos. |
| Un correo o varios | Un solo correo resumen por corrida, con todos los documentos que tocan aviso. |
| Si el cron falla un día | El aviso sale en la siguiente corrida: se envía el umbral más urgente que el documento ya cruzó y que no se haya enviado para esa fecha de vencimiento. |
| Documento ya vencido | No genera correo. Se ve en el panel en rojo, arriba de la lista. |
| Renovar | Pide fecha nueva, posterior a la actual. Al cambiar la fecha, los avisos vuelven a empezar solos (el registro de envíos va atado a la fecha de vencimiento). |
| Adjuntar el archivo | Fuera de alcance. Hay un campo de notas. |

## File Structure

| Archivo | Responsabilidad |
|---|---|
| `prisma/schema.prisma` (modificar) | Modelos `TrackedDocument` y `DocumentReminderLog`. |
| `prisma/migrations/20261229120000_document_reminders/migration.sql` (crear) | Crea las dos tablas. |
| `src/lib/document-reminders.ts` (crear) | Lógica pura: fechas, umbrales, urgencia, selección de avisos pendientes, HTML del correo. Sin imports del proyecto. |
| `src/lib/document-reminders.test.ts` (crear) | Tests del módulo puro. |
| `src/lib/document-reminder-job.ts` (crear) | Lee la base, arma destinatarios, envía y registra. |
| `src/lib/permissions.ts` (modificar) | `can.manageDocuments`. |
| `src/app/admin/_actions/documents.ts` (crear) | Server actions: crear/editar, renovar, borrar, enviar ahora. |
| `src/app/api/cron/document-reminders/route.ts` (crear) | Endpoint del cron, protegido con `CRON_SECRET`. |
| `src/app/admin/(dashboard)/documentos/page.tsx` (crear) | Dashboard: resumen, por tipo, lista por urgencia. |
| `src/app/admin/(dashboard)/documentos/document-form.tsx` (crear) | Formulario crear/editar (cliente). |
| `src/app/admin/(dashboard)/documentos/nuevo/page.tsx` (crear) | Página "nuevo". |
| `src/app/admin/(dashboard)/documentos/[id]/page.tsx` (crear) | Página "editar". |
| `src/app/admin/(dashboard)/documentos/renew-button.tsx` (crear) | Botón + diálogo de renovación (cliente). |
| `src/app/admin/(dashboard)/documentos/send-now-button.tsx` (crear) | Botón "Enviar avisos ahora" (cliente). |
| `src/components/admin/sidebar.tsx` (modificar) | Link "Documentos". |
| `package.json` (modificar) | Script `test`. |
| `.env.example`, `README.md` (modificar) | Variables nuevas, cron del cPanel, pasos de deploy. |

---

### Task 1: Lógica pura de recordatorios (con tests)

**Files:**
- Create: `src/lib/document-reminders.ts`
- Create: `src/lib/document-reminders.test.ts`
- Modify: `package.json` (bloque `scripts`)

**Interfaces:**
- Consumes: nada.
- Produces (todo exportado desde `src/lib/document-reminders.ts`):
  - `REMINDER_THRESHOLDS: readonly [60, 30, 21, 14, 7]`
  - `type ReminderThreshold = 60 | 30 | 21 | 14 | 7`
  - `THRESHOLD_LABEL: Record<ReminderThreshold, string>`
  - `todayInBogota(now?: Date): string` → `"YYYY-MM-DD"`
  - `toDateOnly(date: Date): string` → `"YYYY-MM-DD"` leyendo en UTC
  - `parseDateOnly(value: string): Date | null` → medianoche UTC, `null` si es inválida
  - `daysUntil(expiresAt: string, today: string): number`
  - `dueThreshold(daysLeft: number): ReminderThreshold | null`
  - `type Urgency = "expired" | "critical" | "soon" | "upcoming" | "ok"`
  - `urgencyOf(daysLeft: number): Urgency`
  - `formatDateOnlyEs(value: string): string`
  - `daysLeftLabel(daysLeft: number): string`
  - `type ReminderCandidate = { id: string; name: string; type: string; expiresAt: string; sent: { expiresAt: string; daysBefore: number }[] }`
  - `type DueReminder = { id: string; name: string; type: string; expiresAt: string; daysLeft: number; threshold: ReminderThreshold }`
  - `selectDueReminders(docs: ReminderCandidate[], today: string): DueReminder[]`
  - `documentReminderEmailHtml(items: DueReminder[], adminUrl: string): string`

- [ ] **Step 1: Instalar dependencias y agregar el script de test**

Run: `npm install`
Expected: termina sin error (el `postinstall` corre `prisma generate`).

En `package.json`, dentro de `"scripts"`, agregar esta línea justo después de `"lint": "eslint .",`:

```json
    "test": "tsx --test src/lib/document-reminders.test.ts",
```

- [ ] **Step 2: Escribir los tests (fallan)**

Crear `src/lib/document-reminders.test.ts`:

```ts
import { test } from "node:test";
import assert from "node:assert/strict";
import {
  REMINDER_THRESHOLDS,
  todayInBogota,
  toDateOnly,
  parseDateOnly,
  daysUntil,
  dueThreshold,
  urgencyOf,
  formatDateOnlyEs,
  daysLeftLabel,
  selectDueReminders,
  documentReminderEmailHtml,
  type ReminderCandidate,
} from "./document-reminders";

test("los umbrales son 60, 30, 21, 14 y 7 días", () => {
  assert.deepEqual([...REMINDER_THRESHOLDS], [60, 30, 21, 14, 7]);
});

test("todayInBogota usa la zona de Bogotá, no UTC", () => {
  // 03:00 UTC del 1 de marzo son las 22:00 del 28 de febrero en Bogotá.
  assert.equal(todayInBogota(new Date("2027-03-01T03:00:00Z")), "2027-02-28");
  assert.equal(todayInBogota(new Date("2027-03-01T05:00:00Z")), "2027-03-01");
});

test("toDateOnly lee la fecha en UTC", () => {
  assert.equal(toDateOnly(new Date("2027-03-15T00:00:00.000Z")), "2027-03-15");
});

test("parseDateOnly acepta YYYY-MM-DD y rechaza lo demás", () => {
  assert.equal(parseDateOnly("2027-03-15")?.toISOString(), "2027-03-15T00:00:00.000Z");
  assert.equal(parseDateOnly("2027-02-31"), null);
  assert.equal(parseDateOnly("15/03/2027"), null);
  assert.equal(parseDateOnly(""), null);
});

test("daysUntil cuenta días calendario, negativo si ya venció", () => {
  assert.equal(daysUntil("2027-03-08", "2027-03-01"), 7);
  assert.equal(daysUntil("2027-03-01", "2027-03-01"), 0);
  assert.equal(daysUntil("2027-02-27", "2027-03-01"), -2);
  assert.equal(daysUntil("2028-03-01", "2027-03-01"), 366); // 2028 es bisiesto
});

test("dueThreshold devuelve el umbral más urgente ya cruzado", () => {
  assert.equal(dueThreshold(61), null);
  assert.equal(dueThreshold(60), 60);
  assert.equal(dueThreshold(45), 60);
  assert.equal(dueThreshold(30), 30);
  assert.equal(dueThreshold(22), 30);
  assert.equal(dueThreshold(21), 21);
  assert.equal(dueThreshold(14), 14);
  assert.equal(dueThreshold(8), 14);
  assert.equal(dueThreshold(7), 7);
  assert.equal(dueThreshold(0), 7);
  assert.equal(dueThreshold(-1), null);
});

test("urgencyOf clasifica por días restantes", () => {
  assert.equal(urgencyOf(-1), "expired");
  assert.equal(urgencyOf(0), "critical");
  assert.equal(urgencyOf(7), "critical");
  assert.equal(urgencyOf(8), "soon");
  assert.equal(urgencyOf(30), "soon");
  assert.equal(urgencyOf(31), "upcoming");
  assert.equal(urgencyOf(60), "upcoming");
  assert.equal(urgencyOf(61), "ok");
});

test("formatDateOnlyEs escribe la fecha en español sin correrse de día", () => {
  assert.equal(formatDateOnlyEs("2027-03-01"), "1 de marzo de 2027");
  assert.equal(formatDateOnlyEs("2027-12-31"), "31 de diciembre de 2027");
});

test("daysLeftLabel", () => {
  assert.equal(daysLeftLabel(-3), "Venció hace 3 días");
  assert.equal(daysLeftLabel(-1), "Venció hace 1 día");
  assert.equal(daysLeftLabel(0), "Vence hoy");
  assert.equal(daysLeftLabel(1), "Vence mañana");
  assert.equal(daysLeftLabel(14), "Vence en 14 días");
});

const doc = (over: Partial<ReminderCandidate>): ReminderCandidate => ({
  id: "d1",
  name: "Póliza todo riesgo",
  type: "Póliza",
  expiresAt: "2027-03-31",
  sent: [],
  ...over,
});

test("selectDueReminders: avisa cuando cruza un umbral sin aviso previo", () => {
  const due = selectDueReminders([doc({})], "2027-03-01"); // faltan 30
  assert.equal(due.length, 1);
  assert.equal(due[0].threshold, 30);
  assert.equal(due[0].daysLeft, 30);
});

test("selectDueReminders: no repite un aviso ya enviado para esa fecha", () => {
  const due = selectDueReminders(
    [doc({ sent: [{ expiresAt: "2027-03-31", daysBefore: 30 }] })],
    "2027-03-01",
  );
  assert.deepEqual(due, []);
});

test("selectDueReminders: tras renovar, los avisos empiezan de nuevo", () => {
  // Se avisó a 30 días del vencimiento viejo; la fecha nueva vuelve a estar a 30.
  const due = selectDueReminders(
    [doc({ expiresAt: "2028-03-31", sent: [{ expiresAt: "2027-03-31", daysBefore: 30 }] })],
    "2028-03-01",
  );
  assert.equal(due.length, 1);
  assert.equal(due[0].threshold, 30);
});

test("selectDueReminders: si el cron faltó, avisa en la siguiente corrida", () => {
  // Se envió el de 30; hoy faltan 19 (el de 21 nunca salió).
  const due = selectDueReminders(
    [doc({ sent: [{ expiresAt: "2027-03-31", daysBefore: 30 }] })],
    "2027-03-12",
  );
  assert.equal(due[0].threshold, 21);
  assert.equal(due[0].daysLeft, 19);
});

test("selectDueReminders: ignora vencidos y lejanos, ordena por urgencia", () => {
  const due = selectDueReminders(
    [
      doc({ id: "lejos", expiresAt: "2027-09-01" }),
      doc({ id: "vencido", expiresAt: "2027-02-20" }),
      doc({ id: "mes", expiresAt: "2027-03-31" }),
      doc({ id: "semana", expiresAt: "2027-03-06" }),
    ],
    "2027-03-01",
  );
  assert.deepEqual(due.map((d) => d.id), ["semana", "mes"]);
});

test("documentReminderEmailHtml escapa HTML y enlaza al panel", () => {
  const html = documentReminderEmailHtml(
    [
      {
        id: "d1",
        name: "<script>x</script>",
        type: "Póliza & seguros",
        expiresAt: "2027-03-08",
        daysLeft: 7,
        threshold: 7,
      },
    ],
    "https://palmasmall.com/admin/documentos",
  );
  assert.ok(!html.includes("<script>"));
  assert.ok(html.includes("&lt;script&gt;"));
  assert.ok(html.includes("Póliza &amp; seguros"));
  assert.ok(html.includes("8 de marzo de 2027"));
  assert.ok(html.includes("Vence en 7 días"));
  assert.ok(html.includes('href="https://palmasmall.com/admin/documentos"'));
});
```

- [ ] **Step 3: Correr los tests y confirmar que fallan**

Run: `npm test`
Expected: FAIL — `Cannot find module './document-reminders'` (o equivalente `ERR_MODULE_NOT_FOUND`).

- [ ] **Step 4: Implementar el módulo**

Crear `src/lib/document-reminders.ts`:

```ts
/**
 * Lógica pura de los recordatorios de documentos: fechas, umbrales y selección
 * de avisos pendientes. No importa nada del proyecto (ni Prisma ni Next) para
 * poder probarse con `npm test`.
 *
 * Las fechas de vencimiento son días calendario sin hora. Viajan como string
 * "YYYY-MM-DD" y "hoy" se calcula siempre en la zona de Bogotá: así el resultado
 * no depende de la zona horaria del servidor.
 */

/** Días antes del vencimiento en los que se avisa: 2 meses, 1 mes, 3, 2 y 1 semana. */
export const REMINDER_THRESHOLDS = [60, 30, 21, 14, 7] as const;
export type ReminderThreshold = (typeof REMINDER_THRESHOLDS)[number];

export const THRESHOLD_LABEL: Record<ReminderThreshold, string> = {
  60: "2 meses",
  30: "1 mes",
  21: "3 semanas",
  14: "2 semanas",
  7: "1 semana",
};

const DAY_MS = 24 * 60 * 60 * 1000;

const MONTHS_ES = [
  "enero", "febrero", "marzo", "abril", "mayo", "junio",
  "julio", "agosto", "septiembre", "octubre", "noviembre", "diciembre",
];

/** Fecha de hoy en Bogotá como "YYYY-MM-DD". */
export function todayInBogota(now: Date = new Date()): string {
  // en-CA formatea como YYYY-MM-DD.
  return new Intl.DateTimeFormat("en-CA", {
    timeZone: "America/Bogota",
    year: "numeric",
    month: "2-digit",
    day: "2-digit",
  }).format(now);
}

/** Date de una columna @db.Date (medianoche UTC) → "YYYY-MM-DD". */
export function toDateOnly(date: Date): string {
  return date.toISOString().slice(0, 10);
}

/** "YYYY-MM-DD" → Date a medianoche UTC. null si el formato o la fecha no existen. */
export function parseDateOnly(value: string): Date | null {
  if (!/^\d{4}-\d{2}-\d{2}$/.test(value)) return null;
  const date = new Date(`${value}T00:00:00.000Z`);
  if (Number.isNaN(date.getTime())) return null;
  // Descarta fechas como 2027-02-31, que JavaScript corre a marzo.
  return toDateOnly(date) === value ? date : null;
}

/** Días calendario desde `today` hasta `expiresAt`. Negativo si ya venció. */
export function daysUntil(expiresAt: string, today: string): number {
  const end = parseDateOnly(expiresAt);
  const start = parseDateOnly(today);
  if (!end || !start) throw new Error(`Fecha inválida: ${expiresAt} / ${today}`);
  return Math.round((end.getTime() - start.getTime()) / DAY_MS);
}

/**
 * Umbral que corresponde avisar con `daysLeft` días restantes: el más urgente
 * que ya se cruzó. Con 19 días devuelve 21; con 45, 60. null si falta más de
 * 60 días o si ya venció.
 */
export function dueThreshold(daysLeft: number): ReminderThreshold | null {
  if (daysLeft < 0) return null;
  let match: ReminderThreshold | null = null;
  for (const threshold of REMINDER_THRESHOLDS) {
    if (daysLeft <= threshold) match = threshold; // la lista va de mayor a menor
  }
  return match;
}

export type Urgency = "expired" | "critical" | "soon" | "upcoming" | "ok";

export function urgencyOf(daysLeft: number): Urgency {
  if (daysLeft < 0) return "expired";
  if (daysLeft <= 7) return "critical";
  if (daysLeft <= 30) return "soon";
  if (daysLeft <= 60) return "upcoming";
  return "ok";
}

/** "2027-03-01" → "1 de marzo de 2027". */
export function formatDateOnlyEs(value: string): string {
  const [year, month, day] = value.split("-").map(Number);
  return `${day} de ${MONTHS_ES[month - 1]} de ${year}`;
}

export function daysLeftLabel(daysLeft: number): string {
  if (daysLeft < 0) {
    const n = Math.abs(daysLeft);
    return `Venció hace ${n} ${n === 1 ? "día" : "días"}`;
  }
  if (daysLeft === 0) return "Vence hoy";
  if (daysLeft === 1) return "Vence mañana";
  return `Vence en ${daysLeft} días`;
}

export type ReminderCandidate = {
  id: string;
  name: string;
  type: string;
  expiresAt: string;
  /** Avisos ya enviados para este documento (de cualquier fecha de vencimiento). */
  sent: { expiresAt: string; daysBefore: number }[];
};

export type DueReminder = {
  id: string;
  name: string;
  type: string;
  expiresAt: string;
  daysLeft: number;
  threshold: ReminderThreshold;
};

/**
 * Documentos a los que hay que avisar hoy. Un aviso se identifica por
 * (documento, fecha de vencimiento, umbral): al renovar cambia la fecha y los
 * avisos vuelven a empezar sin borrar nada.
 */
export function selectDueReminders(docs: ReminderCandidate[], today: string): DueReminder[] {
  const due: DueReminder[] = [];
  for (const doc of docs) {
    const daysLeft = daysUntil(doc.expiresAt, today);
    const threshold = dueThreshold(daysLeft);
    if (threshold === null) continue;
    const alreadySent = doc.sent.some(
      (s) => s.expiresAt === doc.expiresAt && s.daysBefore === threshold,
    );
    if (alreadySent) continue;
    due.push({
      id: doc.id,
      name: doc.name,
      type: doc.type,
      expiresAt: doc.expiresAt,
      daysLeft,
      threshold,
    });
  }
  return due.sort((a, b) => a.daysLeft - b.daysLeft || a.name.localeCompare(b.name, "es"));
}

function esc(s: string): string {
  return s.replace(
    /[&<>"]/g,
    (c) => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;" })[c]!,
  );
}

/** HTML del correo resumen con los documentos por vencer. */
export function documentReminderEmailHtml(items: DueReminder[], adminUrl: string): string {
  const rows = items
    .map(
      (item) => `
      <tr>
        <td style="padding:10px 12px;border-bottom:1px solid #e5e7eb;color:#111827;font-weight:600">${esc(item.name)}</td>
        <td style="padding:10px 12px;border-bottom:1px solid #e5e7eb;color:#6b7280">${esc(item.type)}</td>
        <td style="padding:10px 12px;border-bottom:1px solid #e5e7eb;color:#111827">${esc(formatDateOnlyEs(item.expiresAt))}</td>
        <td style="padding:10px 12px;border-bottom:1px solid #e5e7eb;color:${item.daysLeft <= 7 ? "#b91c1c" : "#92400e"};font-weight:600">${esc(daysLeftLabel(item.daysLeft))}</td>
      </tr>`,
    )
    .join("");
  const count = items.length;
  return `
  <div style="font-family:system-ui,-apple-system,Segoe UI,Roboto,sans-serif;max-width:640px;margin:0 auto">
    <h2 style="color:#066939;margin:0 0 4px">Documentos por vencer</h2>
    <p style="color:#6b7280;margin:0 0 16px">Palmas Mall · ${count} ${count === 1 ? "documento necesita" : "documentos necesitan"} atención</p>
    <table style="width:100%;border-collapse:collapse;background:#f9fafb;border-radius:12px;overflow:hidden;font-size:14px">
      <tr>
        <th style="padding:10px 12px;text-align:left;color:#6b7280;font-size:12px">Documento</th>
        <th style="padding:10px 12px;text-align:left;color:#6b7280;font-size:12px">Tipo</th>
        <th style="padding:10px 12px;text-align:left;color:#6b7280;font-size:12px">Vence</th>
        <th style="padding:10px 12px;text-align:left;color:#6b7280;font-size:12px">Estado</th>
      </tr>${rows}
    </table>
    <p style="margin:20px 0 0">
      <a href="${esc(adminUrl)}" style="display:inline-block;background:#066939;color:#ffffff;text-decoration:none;font-weight:600;padding:10px 20px;border-radius:999px">Abrir el panel de documentos</a>
    </p>
    <p style="margin:16px 0 0;color:#9ca3af;font-size:12px">Al renovar un documento en el panel, los avisos se reinician con la fecha nueva.</p>
  </div>`;
}
```

- [ ] **Step 5: Correr los tests y confirmar que pasan**

Run: `npm test`
Expected: PASS — `# pass 15`, `# fail 0`.

- [ ] **Step 6: Lint**

Run: `npx eslint src/lib/document-reminders.ts src/lib/document-reminders.test.ts`
Expected: sin salida (0 errores).

- [ ] **Step 7: Commit**

```bash
git add package.json src/lib/document-reminders.ts src/lib/document-reminders.test.ts
git commit -m "feat: lógica de umbrales y fechas para recordatorios de documentos"
```

---

### Task 2: Modelo de datos y migración

**Files:**
- Modify: `prisma/schema.prisma` (agregar al final del archivo, después de `model AuditLog`)
- Create: `prisma/migrations/20261229120000_document_reminders/migration.sql`

**Interfaces:**
- Consumes: nada.
- Produces: `prisma.trackedDocument` (campos `id: string`, `name: string`, `type: string`, `expiresAt: Date`, `notes: string`, `createdAt: Date`, `updatedAt: Date`, relación `reminders`) y `prisma.documentReminderLog` (campos `id`, `documentId: string`, `expiresAt: Date`, `daysBefore: number`, `sentAt: Date`; único por `[documentId, expiresAt, daysBefore]`).

- [ ] **Step 1: Agregar los modelos al schema**

Al final de `prisma/schema.prisma` agregar:

```prisma

// ─────────────────────── Recordatorios de documentos ───────────────────────
// Solo SUPER_ADMIN. Se llama TrackedDocument y no Document para no chocar con
// el tipo Document del DOM en TypeScript.

model TrackedDocument {
  id        String   @id @default(cuid())
  name      String
  type      String // texto libre: Póliza, Licencia, Contrato…
  expiresAt DateTime @db.Date
  notes     String   @default("")
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  reminders DocumentReminderLog[]

  @@index([expiresAt])
  @@index([type])
}

// Un aviso enviado. La clave incluye la fecha de vencimiento: al renovar el
// documento la fecha cambia y los avisos vuelven a empezar sin borrar nada.
model DocumentReminderLog {
  id         String          @id @default(cuid())
  documentId String
  document   TrackedDocument @relation(fields: [documentId], references: [id], onDelete: Cascade)
  expiresAt  DateTime        @db.Date
  daysBefore Int // 60 | 30 | 21 | 14 | 7
  sentAt     DateTime        @default(now())

  @@unique([documentId, expiresAt, daysBefore])
}
```

- [ ] **Step 2: Escribir la migración**

Crear `prisma/migrations/20261229120000_document_reminders/migration.sql`:

```sql
-- Recordatorios de documentos: documentos con fecha de vencimiento y el
-- registro de los avisos ya enviados. Solo agrega tablas, no toca las existentes.

-- CreateTable
CREATE TABLE "TrackedDocument" (
    "id" TEXT NOT NULL,
    "name" TEXT NOT NULL,
    "type" TEXT NOT NULL,
    "expiresAt" DATE NOT NULL,
    "notes" TEXT NOT NULL DEFAULT '',
    "createdAt" TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP,
    "updatedAt" TIMESTAMP(3) NOT NULL,

    CONSTRAINT "TrackedDocument_pkey" PRIMARY KEY ("id")
);

-- CreateTable
CREATE TABLE "DocumentReminderLog" (
    "id" TEXT NOT NULL,
    "documentId" TEXT NOT NULL,
    "expiresAt" DATE NOT NULL,
    "daysBefore" INTEGER NOT NULL,
    "sentAt" TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT "DocumentReminderLog_pkey" PRIMARY KEY ("id")
);

-- CreateIndex
CREATE INDEX "TrackedDocument_expiresAt_idx" ON "TrackedDocument"("expiresAt");

-- CreateIndex
CREATE INDEX "TrackedDocument_type_idx" ON "TrackedDocument"("type");

-- CreateIndex
CREATE UNIQUE INDEX "DocumentReminderLog_documentId_expiresAt_daysBefore_key" ON "DocumentReminderLog"("documentId", "expiresAt", "daysBefore");

-- AddForeignKey
ALTER TABLE "DocumentReminderLog" ADD CONSTRAINT "DocumentReminderLog_documentId_fkey" FOREIGN KEY ("documentId") REFERENCES "TrackedDocument"("id") ON DELETE CASCADE ON UPDATE CASCADE;
```

- [ ] **Step 3: Validar el schema y regenerar el cliente**

Run: `DATABASE_URL="postgresql://x:x@localhost:5432/x" npx prisma validate`
Expected: `The schema at prisma/schema.prisma is valid`

Run: `npx prisma generate`
Expected: `Generated Prisma Client`

- [ ] **Step 4: Comprobar que la migración coincide con el schema**

Necesita un Postgres local vacío. Con Docker:

```bash
docker run -d --name palmasmall-pg -e POSTGRES_USER=palmas -e POSTGRES_PASSWORD=palmas -e POSTGRES_DB=palmasmall -p 127.0.0.1:5433:5432 postgres:16-alpine
```

```bash
DATABASE_URL="postgresql://palmas:palmas@127.0.0.1:5433/palmasmall" npx prisma migrate deploy
```

Expected: `All migrations have been successfully applied.` (incluye `20261229120000_document_reminders`).

```bash
DATABASE_URL="postgresql://palmas:palmas@127.0.0.1:5433/palmasmall" npx prisma migrate diff --from-url "postgresql://palmas:palmas@127.0.0.1:5433/palmasmall" --to-schema-datamodel prisma/schema.prisma --exit-code
```

Expected: `No difference detected.` y código de salida 0. Si muestra diferencias, corregir `migration.sql` hasta que no haya ninguna (borrar la base y volver a aplicar).

Si no hay Docker ni Postgres disponibles: dejar este paso sin marcar y decirlo en el reporte de la tarea. No se da por verificado.

- [ ] **Step 5: Commit**

```bash
git add prisma/schema.prisma prisma/migrations/20261229120000_document_reminders/migration.sql
git commit -m "feat: tablas de documentos y registro de avisos enviados"
```

---

### Task 3: Job de envío y endpoint del cron

**Files:**
- Create: `src/lib/document-reminder-job.ts`
- Create: `src/app/api/cron/document-reminders/route.ts`

**Interfaces:**
- Consumes:
  - De Task 1 (`@/lib/document-reminders`): `REMINDER_THRESHOLDS`, `todayInBogota`, `toDateOnly`, `parseDateOnly`, `selectDueReminders`, `documentReminderEmailHtml`.
  - De Task 2: `prisma.trackedDocument`, `prisma.documentReminderLog`.
  - Ya existentes: `sendEmail({ to, subject, html })` de `@/lib/email` (devuelve `{ ok: true } | { ok: false; skipped?: boolean; error?: string }`), `siteUrl(path)` de `@/lib/utils`.
- Produces:
  - `type ReminderRunResult = { ok: boolean; due: number; recipients: number; error?: string }`
  - `reminderRecipients(): Promise<string[]>`
  - `runDocumentReminders(now?: Date): Promise<ReminderRunResult>`
  - Ruta `GET|POST /api/cron/document-reminders` con cabecera `Authorization: Bearer <CRON_SECRET>`.

- [ ] **Step 1: Escribir el job**

Crear `src/lib/document-reminder-job.ts`:

```ts
import { prisma } from "@/lib/prisma";
import { sendEmail } from "@/lib/email";
import { siteUrl } from "@/lib/utils";
import {
  REMINDER_THRESHOLDS,
  todayInBogota,
  toDateOnly,
  parseDateOnly,
  selectDueReminders,
  documentReminderEmailHtml,
} from "@/lib/document-reminders";

export type ReminderRunResult = {
  ok: boolean;
  /** Documentos a los que tocaba avisar en esta corrida. */
  due: number;
  recipients: number;
  error?: string;
};

const DAY_MS = 24 * 60 * 60 * 1000;

/**
 * Quién recibe los avisos: todos los SUPER_ADMIN activos, más los correos de
 * DOCUMENT_REMINDER_EMAIL_TO (opcional, separados por coma).
 */
export async function reminderRecipients(): Promise<string[]> {
  const admins = await prisma.user.findMany({
    where: { role: "SUPER_ADMIN", active: true },
    select: { email: true },
  });
  const extra = (process.env.DOCUMENT_REMINDER_EMAIL_TO || "")
    .split(",")
    .map((email) => email.trim().toLowerCase())
    .filter(Boolean);
  return [...new Set([...admins.map((a) => a.email.toLowerCase()), ...extra])];
}

/**
 * Envía un correo resumen con los documentos que cruzaron un umbral de aviso
 * (60/30/21/14/7 días) y registra cada aviso. Se puede correr las veces que
 * sea: lo ya avisado no se repite, y si el correo falla no se registra nada,
 * así la siguiente corrida lo reintenta.
 */
export async function runDocumentReminders(now: Date = new Date()): Promise<ReminderRunResult> {
  const today = todayInBogota(now);
  const from = parseDateOnly(today)!;
  const horizon = new Date(from.getTime() + REMINDER_THRESHOLDS[0] * DAY_MS);

  const docs = await prisma.trackedDocument.findMany({
    where: { expiresAt: { gte: from, lte: horizon } },
    include: { reminders: { select: { expiresAt: true, daysBefore: true } } },
  });

  const due = selectDueReminders(
    docs.map((doc) => ({
      id: doc.id,
      name: doc.name,
      type: doc.type,
      expiresAt: toDateOnly(doc.expiresAt),
      sent: doc.reminders.map((r) => ({
        expiresAt: toDateOnly(r.expiresAt),
        daysBefore: r.daysBefore,
      })),
    })),
    today,
  );
  if (due.length === 0) return { ok: true, due: 0, recipients: 0 };

  const to = await reminderRecipients();
  if (to.length === 0) {
    return { ok: false, due: due.length, recipients: 0, error: "No hay destinatarios para los avisos" };
  }

  const subject =
    due.length === 1
      ? `Palmas Mall · 1 documento por vencer: ${due[0].name}`
      : `Palmas Mall · ${due.length} documentos por vencer`;

  const result = await sendEmail({
    to,
    subject,
    html: documentReminderEmailHtml(due, siteUrl("/admin/documentos")),
  });
  if (!result.ok) {
    const error = result.skipped
      ? "El correo no está configurado (SMTP_HOST o RESEND_API_KEY)"
      : `No se pudo enviar el correo (${result.error ?? "error desconocido"})`;
    console.error(`[documentos] ${error}`);
    return { ok: false, due: due.length, recipients: to.length, error };
  }

  await prisma.documentReminderLog.createMany({
    data: due.map((item) => ({
      documentId: item.id,
      expiresAt: parseDateOnly(item.expiresAt)!,
      daysBefore: item.threshold,
    })),
    skipDuplicates: true,
  });

  console.log(`[documentos] aviso enviado: ${due.length} documento(s) a ${to.length} destinatario(s)`);
  return { ok: true, due: due.length, recipients: to.length };
}
```

- [ ] **Step 2: Escribir el endpoint del cron**

Crear `src/app/api/cron/document-reminders/route.ts`:

```ts
import { timingSafeEqual } from "node:crypto";
import { NextResponse } from "next/server";
import { runDocumentReminders } from "@/lib/document-reminder-job";

export const dynamic = "force-dynamic";

/**
 * Dispara los avisos de documentos por vencer. Lo llama una vez al día el
 * Cron Job del cPanel (ver README):
 *
 *   curl -fsS -m 60 -H "Authorization: Bearer $CRON_SECRET" \
 *     https://palmasmall.com/api/cron/document-reminders
 *
 * Es seguro llamarlo de más: lo ya avisado no se repite.
 */
function authorized(request: Request, secret: string): boolean {
  const given = Buffer.from(request.headers.get("authorization") || "");
  const expected = Buffer.from(`Bearer ${secret}`);
  return given.length === expected.length && timingSafeEqual(given, expected);
}

export async function GET(request: Request) {
  const secret = process.env.CRON_SECRET;
  if (!secret) {
    return NextResponse.json({ error: "CRON_SECRET no está configurado" }, { status: 503 });
  }
  if (!authorized(request, secret)) {
    return NextResponse.json({ error: "No autorizado" }, { status: 401 });
  }
  try {
    const result = await runDocumentReminders();
    return NextResponse.json(result, { status: result.ok ? 200 : 500 });
  } catch (error) {
    console.error("[cron] document-reminders", error);
    return NextResponse.json({ ok: false, error: "Error interno" }, { status: 500 });
  }
}

export const POST = GET;
```

- [ ] **Step 3: Typecheck y lint**

Run: `npx tsc --noEmit`
Expected: sin salida.

Run: `npx eslint src/lib/document-reminder-job.ts src/app/api/cron`
Expected: sin salida.

- [ ] **Step 4: Probar el endpoint contra la base local**

Requiere el Postgres local de Task 2 Step 4 y un `.env` con `DATABASE_URL="postgresql://palmas:palmas@127.0.0.1:5433/palmasmall"`, `AUTH_SECRET` (cualquier valor), `ADMIN_EMAIL`, `ADMIN_PASSWORD` (12+ caracteres) y `CRON_SECRET="prueba-local"`. Dejar `SMTP_HOST` y `RESEND_API_KEY` sin definir.

```bash
npx prisma db seed
```

```bash
npm run dev
```

En otra terminal:

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:3000/api/cron/document-reminders
```
Expected: `401`

```bash
curl -s -H "Authorization: Bearer mala" -o /dev/null -w "%{http_code}\n" http://localhost:3000/api/cron/document-reminders
```
Expected: `401`

```bash
curl -s -H "Authorization: Bearer prueba-local" http://localhost:3000/api/cron/document-reminders
```
Expected: `{"ok":true,"due":0,"recipients":0}` (todavía no hay documentos).

Insertar un documento que vence en 10 días y volver a llamar:

```bash
DATABASE_URL="postgresql://palmas:palmas@127.0.0.1:5433/palmasmall" npx prisma db execute --stdin <<'SQL'
INSERT INTO "TrackedDocument" ("id","name","type","expiresAt","updatedAt")
VALUES ('doc-prueba','Póliza de prueba','Póliza', CURRENT_DATE + 10, NOW());
SQL
```

```bash
curl -s -H "Authorization: Bearer prueba-local" http://localhost:3000/api/cron/document-reminders
```
Expected: HTTP 500 con `{"ok":false,"due":1,"recipients":1,"error":"El correo no está configurado (SMTP_HOST o RESEND_API_KEY)"}`. Confirma que detecta el documento, encuentra al SUPER_ADMIN y que, sin correo, no registra el aviso.

Si no hay Postgres disponible: dejar este paso sin marcar y reportarlo.

- [ ] **Step 5: Commit**

```bash
git add src/lib/document-reminder-job.ts src/app/api/cron/document-reminders/route.ts
git commit -m "feat: job y endpoint de cron para avisos de documentos por vencer"
```

---

### Task 4: Server actions y permiso

**Files:**
- Modify: `src/lib/permissions.ts` (objeto `can`, al final del archivo)
- Create: `src/app/admin/_actions/documents.ts`

**Interfaces:**
- Consumes:
  - De Task 1: `parseDateOnly`, `toDateOnly`.
  - De Task 2: `prisma.trackedDocument`.
  - De Task 3: `runDocumentReminders(): Promise<ReminderRunResult>`.
  - Ya existentes: `requireActionUser(minimum)` y `type SessionUser` de `@/lib/permissions`; `logAudit(user, { action, entity, entityId, entityName, changes })` de `@/lib/audit`; `type FormState` de `@/components/admin/form-helpers`; `zodErrors(error)` y `type ActionResult = { ok: boolean; error?: string }` de `./helpers`.
- Produces (desde `@/app/admin/_actions/documents`):
  - `upsertDocument(_prev: FormState, formData: FormData): Promise<FormState>` — campos del form: `id` (opcional), `name`, `type`, `expiresAt` (`YYYY-MM-DD`), `notes`.
  - `renewDocument(id: string, newExpiresAt: string): Promise<ActionResult>`
  - `deleteDocument(id: string): Promise<ActionResult>`
  - `sendDocumentRemindersNow(): Promise<ActionResult & { due?: number }>`
  - `can.manageDocuments(u)` en `@/lib/permissions`.

- [ ] **Step 1: Agregar el permiso**

En `src/lib/permissions.ts`, dentro del objeto `can`, agregar después de la línea `manageSettings`:

```ts
  manageDocuments: (u: { role: Role }) => hasRole(u, "SUPER_ADMIN"),
```

- [ ] **Step 2: Escribir las actions**

Crear `src/app/admin/_actions/documents.ts`:

```ts
"use server";

import { revalidatePath } from "next/cache";
import { z } from "zod";
import { prisma } from "@/lib/prisma";
import { requireActionUser, type SessionUser } from "@/lib/permissions";
import { logAudit } from "@/lib/audit";
import { parseDateOnly, toDateOnly } from "@/lib/document-reminders";
import { runDocumentReminders } from "@/lib/document-reminder-job";
import type { FormState } from "@/components/admin/form-helpers";
import { zodErrors, type ActionResult } from "./helpers";

// Todo este archivo es solo para SUPER_ADMIN: los documentos no pasan por la
// papelera (que ven los ADMIN), así que el borrado es definitivo.

const documentSchema = z.object({
  name: z.string().trim().min(2, "Escribe el nombre del documento").max(200),
  type: z.string().trim().min(2, "Indica el tipo de documento").max(80),
  expiresAt: z.string().refine((v) => parseDateOnly(v) !== null, "Fecha de vencimiento inválida"),
  notes: z.string().max(2000, "Máximo 2000 caracteres"),
});

export async function upsertDocument(_prev: FormState, formData: FormData): Promise<FormState> {
  let user: SessionUser;
  try {
    user = await requireActionUser("SUPER_ADMIN");
  } catch (e) {
    return { ok: false, error: (e as Error).message };
  }

  const parsed = documentSchema.safeParse({
    name: formData.get("name") ?? "",
    type: formData.get("type") ?? "",
    expiresAt: formData.get("expiresAt") ?? "",
    notes: formData.get("notes") ?? "",
  });
  if (!parsed.success) return zodErrors(parsed.error);

  const id = (formData.get("id") as string) || undefined;
  const data = {
    name: parsed.data.name,
    type: parsed.data.type,
    expiresAt: parseDateOnly(parsed.data.expiresAt)!,
    notes: parsed.data.notes.trim(),
  };

  try {
    const doc = id
      ? await prisma.trackedDocument.update({ where: { id }, data })
      : await prisma.trackedDocument.create({ data });
    await logAudit(user, {
      action: id ? "update" : "create",
      entity: "Documento",
      entityId: doc.id,
      entityName: doc.name,
      changes: { tipo: doc.type, vence: parsed.data.expiresAt },
    });
    revalidatePath("/admin/documentos");
    return { ok: true, redirectTo: "/admin/documentos" };
  } catch (error) {
    console.error("[admin] upsertDocument", error);
    return { ok: false, error: "No se pudo guardar el documento" };
  }
}

/** Marca el documento como renovado: guarda la fecha nueva de vencimiento. */
export async function renewDocument(id: string, newExpiresAt: string): Promise<ActionResult> {
  try {
    const user = await requireActionUser("SUPER_ADMIN");
    const next = parseDateOnly(newExpiresAt);
    if (!next) return { ok: false, error: "Fecha de vencimiento inválida" };

    const current = await prisma.trackedDocument.findUnique({ where: { id } });
    if (!current) return { ok: false, error: "El documento ya no existe" };
    if (next.getTime() <= current.expiresAt.getTime()) {
      return { ok: false, error: "La fecha nueva debe ser posterior al vencimiento actual" };
    }

    await prisma.trackedDocument.update({ where: { id }, data: { expiresAt: next } });
    await logAudit(user, {
      action: "update",
      entity: "Documento",
      entityId: id,
      entityName: current.name,
      changes: { renovado: { de: toDateOnly(current.expiresAt), a: newExpiresAt } },
    });
    revalidatePath("/admin/documentos");
    return { ok: true };
  } catch (error) {
    return { ok: false, error: error instanceof Error ? error.message : "No se pudo renovar" };
  }
}

/** Borrado definitivo (el registro de avisos se borra en cascada). */
export async function deleteDocument(id: string): Promise<ActionResult> {
  try {
    const user = await requireActionUser("SUPER_ADMIN");
    const doc = await prisma.trackedDocument.delete({ where: { id } });
    await logAudit(user, {
      action: "destroy",
      entity: "Documento",
      entityId: id,
      entityName: doc.name,
    });
    revalidatePath("/admin/documentos");
    return { ok: true };
  } catch (error) {
    return { ok: false, error: error instanceof Error ? error.message : "No se pudo eliminar" };
  }
}

/** Corre el mismo job que el cron, a mano desde el panel. */
export async function sendDocumentRemindersNow(): Promise<ActionResult & { due?: number }> {
  try {
    await requireActionUser("SUPER_ADMIN");
    const result = await runDocumentReminders();
    return { ok: result.ok, error: result.error, due: result.due };
  } catch (error) {
    return { ok: false, error: error instanceof Error ? error.message : "No se pudieron enviar los avisos" };
  }
}
```

- [ ] **Step 3: Typecheck y lint**

Run: `npx tsc --noEmit`
Expected: sin salida.

Run: `npx eslint src/app/admin/_actions/documents.ts src/lib/permissions.ts`
Expected: sin salida.

- [ ] **Step 4: Commit**

```bash
git add src/lib/permissions.ts src/app/admin/_actions/documents.ts
git commit -m "feat: acciones de admin para crear, renovar y borrar documentos"
```

---

### Task 5: Formulario y páginas de crear / editar

**Files:**
- Create: `src/app/admin/(dashboard)/documentos/document-form.tsx`
- Create: `src/app/admin/(dashboard)/documentos/nuevo/page.tsx`
- Create: `src/app/admin/(dashboard)/documentos/[id]/page.tsx`

**Interfaces:**
- Consumes:
  - De Task 4: `upsertDocument(_prev: FormState, formData: FormData): Promise<FormState>`.
  - De Task 1: `toDateOnly(date: Date): string`.
  - De Task 2: `prisma.trackedDocument`.
  - Ya existentes: `Field`, `FormStateHandler`, `SubmitButton`, `initialFormState` de `@/components/admin/form-helpers`; `AdminCard`, `AdminPageHeader` de `@/components/admin/ui`; `Input` de `@/components/ui/input`; `Textarea` de `@/components/ui/textarea`; `requireUser` de `@/lib/permissions`.
- Produces:
  - `type DocumentFormValues = { id: string; name: string; type: string; expiresAt: string; notes: string }`
  - `DocumentForm({ doc?: DocumentFormValues; types: string[] })`
  - Rutas `/admin/documentos/nuevo` y `/admin/documentos/[id]`.

- [ ] **Step 1: Escribir el formulario**

Crear `src/app/admin/(dashboard)/documentos/document-form.tsx`:

```tsx
"use client";

import { useActionState } from "react";
import { upsertDocument } from "@/app/admin/_actions/documents";
import {
  Field,
  FormStateHandler,
  SubmitButton,
  initialFormState,
} from "@/components/admin/form-helpers";
import { AdminCard } from "@/components/admin/ui";
import { Input } from "@/components/ui/input";
import { Textarea } from "@/components/ui/textarea";

export type DocumentFormValues = {
  id: string;
  name: string;
  type: string;
  /** YYYY-MM-DD */
  expiresAt: string;
  notes: string;
};

export function DocumentForm({ doc, types }: { doc?: DocumentFormValues; types: string[] }) {
  const [state, action] = useActionState(upsertDocument, initialFormState);
  const err = (f: string) => state.fieldErrors?.[f];

  return (
    <form action={action} className="mx-auto max-w-2xl space-y-6">
      <FormStateHandler state={state} />
      {doc ? <input type="hidden" name="id" value={doc.id} /> : null}

      <AdminCard>
        <div className="space-y-5">
          <Field label="Documento *" htmlFor="name" error={err("name")}>
            <Input
              id="name"
              name="name"
              defaultValue={doc?.name}
              placeholder="Ej. Póliza todo riesgo del edificio"
              required
            />
          </Field>
          <div className="grid gap-5 sm:grid-cols-2">
            <Field
              label="Tipo *"
              htmlFor="type"
              error={err("type")}
              hint="Escribe uno nuevo o elige uno ya usado."
            >
              <Input
                id="type"
                name="type"
                list="document-types"
                defaultValue={doc?.type}
                placeholder="Póliza, Licencia, Contrato…"
                autoComplete="off"
                required
              />
              <datalist id="document-types">
                {types.map((t) => (
                  <option key={t} value={t} />
                ))}
              </datalist>
            </Field>
            <Field label="Fecha de vencimiento *" htmlFor="expiresAt" error={err("expiresAt")}>
              <Input
                id="expiresAt"
                name="expiresAt"
                type="date"
                defaultValue={doc?.expiresAt}
                required
              />
            </Field>
          </div>
          <Field
            label="Notas"
            htmlFor="notes"
            error={err("notes")}
            hint="Responsable, número de póliza, con quién se renueva…"
          >
            <Textarea id="notes" name="notes" defaultValue={doc?.notes} className="min-h-[100px]" />
          </Field>
        </div>
      </AdminCard>

      <div className="flex justify-end">
        <SubmitButton>{doc ? "Guardar cambios" : "Crear documento"}</SubmitButton>
      </div>
    </form>
  );
}
```

- [ ] **Step 2: Página "nuevo"**

Crear `src/app/admin/(dashboard)/documentos/nuevo/page.tsx`:

```tsx
import { prisma } from "@/lib/prisma";
import { requireUser } from "@/lib/permissions";
import { AdminPageHeader } from "@/components/admin/ui";
import { DocumentForm } from "../document-form";

export const metadata = { title: "Nuevo documento" };

export default async function NuevoDocumentoPage() {
  await requireUser("SUPER_ADMIN");
  const types = await prisma.trackedDocument.findMany({
    distinct: ["type"],
    select: { type: true },
    orderBy: { type: "asc" },
  });

  return (
    <div>
      <AdminPageHeader
        title="Nuevo documento"
        description="Se avisa por correo a 2 meses, 1 mes, 3 semanas, 2 semanas y 1 semana del vencimiento."
      />
      <DocumentForm types={types.map((t) => t.type)} />
    </div>
  );
}
```

- [ ] **Step 3: Página "editar"**

Crear `src/app/admin/(dashboard)/documentos/[id]/page.tsx`:

```tsx
import { notFound } from "next/navigation";
import { prisma } from "@/lib/prisma";
import { requireUser } from "@/lib/permissions";
import { toDateOnly } from "@/lib/document-reminders";
import { AdminPageHeader } from "@/components/admin/ui";
import { DocumentForm } from "../document-form";

export const metadata = { title: "Editar documento" };

export default async function EditarDocumentoPage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  await requireUser("SUPER_ADMIN");
  const { id } = await params;
  const [doc, types] = await Promise.all([
    prisma.trackedDocument.findUnique({ where: { id } }),
    prisma.trackedDocument.findMany({
      distinct: ["type"],
      select: { type: true },
      orderBy: { type: "asc" },
    }),
  ]);
  if (!doc) notFound();

  return (
    <div>
      <AdminPageHeader title="Editar documento" />
      <DocumentForm
        doc={{
          id: doc.id,
          name: doc.name,
          type: doc.type,
          expiresAt: toDateOnly(doc.expiresAt),
          notes: doc.notes,
        }}
        types={types.map((t) => t.type)}
      />
    </div>
  );
}
```

- [ ] **Step 4: Typecheck y lint**

Run: `npx tsc --noEmit`
Expected: sin salida.

Run: `npx eslint "src/app/admin/(dashboard)/documentos"`
Expected: sin salida.

- [ ] **Step 5: Commit**

```bash
git add "src/app/admin/(dashboard)/documentos"
git commit -m "feat: formulario para crear y editar documentos"
```

---

### Task 6: Dashboard, renovar, enviar ahora y link del sidebar

**Files:**
- Create: `src/app/admin/(dashboard)/documentos/renew-button.tsx`
- Create: `src/app/admin/(dashboard)/documentos/send-now-button.tsx`
- Create: `src/app/admin/(dashboard)/documentos/page.tsx`
- Modify: `src/components/admin/sidebar.tsx` (import de iconos y grupo `"Sistema"` de `NAV`)

**Interfaces:**
- Consumes:
  - De Task 4: `renewDocument(id: string, newExpiresAt: string): Promise<ActionResult>`, `deleteDocument(id: string): Promise<ActionResult>`, `sendDocumentRemindersNow(): Promise<ActionResult & { due?: number }>`.
  - De Task 1: `todayInBogota`, `toDateOnly`, `daysUntil`, `urgencyOf`, `formatDateOnlyEs`, `daysLeftLabel`, `type Urgency`.
  - De Task 2: `prisma.trackedDocument`.
  - De Task 5: rutas `/admin/documentos/nuevo` y `/admin/documentos/[id]`.
  - Ya existentes: `DeleteButton({ action, id, name, permanent })` de `@/components/admin/action-buttons`; `AdminPageHeader`, `AdminCard`, `EmptyState` de `@/components/admin/ui`; `Badge` (variantes `default | warning | danger | muted | outline`) de `@/components/ui/badge`; `Dialog`, `DialogContent`, `DialogTitle`, `DialogDescription` de `@/components/ui/dialog`; `Button` (props `variant="secondary"`, `size="sm"`) de `@/components/ui/button`; `Input`, `Label`; `cn` de `@/lib/utils`.
- Produces: ruta `/admin/documentos` (filtro por tipo con `?tipo=<nombre>`); `RenewButton({ id, name, expiresAt })`; `SendNowButton()`.

- [ ] **Step 1: Botón de renovar**

Crear `src/app/admin/(dashboard)/documentos/renew-button.tsx`:

```tsx
"use client";

import { useState, useTransition } from "react";
import { useRouter } from "next/navigation";
import { toast } from "sonner";
import { ArrowsClockwise } from "@phosphor-icons/react";
import { renewDocument } from "@/app/admin/_actions/documents";
import {
  Dialog,
  DialogContent,
  DialogTitle,
  DialogDescription,
} from "@/components/ui/dialog";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";

/** Marca un documento como renovado pidiendo la fecha nueva de vencimiento. */
export function RenewButton({
  id,
  name,
  expiresAt,
}: {
  id: string;
  name: string;
  /** Vencimiento actual, YYYY-MM-DD. */
  expiresAt: string;
}) {
  const [open, setOpen] = useState(false);
  const [value, setValue] = useState("");
  const [pending, startTransition] = useTransition();
  const router = useRouter();
  const inputId = `renew-${id}`;

  const run = () => {
    startTransition(async () => {
      const result = await renewDocument(id, value);
      if (result.ok) {
        toast.success("Documento renovado");
        setOpen(false);
        setValue("");
        router.refresh();
      } else {
        toast.error(result.error || "No se pudo renovar");
      }
    });
  };

  return (
    <>
      <button
        type="button"
        onClick={() => setOpen(true)}
        className="pressable inline-flex h-9 items-center gap-1.5 rounded-full border border-palm-700/30 bg-white px-4 text-sm font-semibold text-palm-800 transition-colors hover:bg-palm-50"
      >
        <ArrowsClockwise size={15} /> Renovar
      </button>
      <Dialog open={open} onOpenChange={setOpen}>
        <DialogContent>
          <DialogTitle>Renovar documento</DialogTitle>
          <DialogDescription>
            Ingresa la fecha nueva de vencimiento de “{name}”. Los avisos por correo se reinician
            con esa fecha.
          </DialogDescription>
          <div className="mt-5 space-y-2">
            <Label htmlFor={inputId}>Nueva fecha de vencimiento</Label>
            <Input
              id={inputId}
              type="date"
              value={value}
              min={expiresAt}
              onChange={(e) => setValue(e.target.value)}
            />
          </div>
          <div className="mt-6 flex justify-end gap-3">
            <Button variant="secondary" size="sm" onClick={() => setOpen(false)}>
              Cancelar
            </Button>
            <Button size="sm" onClick={run} disabled={pending || !value}>
              {pending ? "Guardando…" : "Guardar fecha nueva"}
            </Button>
          </div>
        </DialogContent>
      </Dialog>
    </>
  );
}
```

- [ ] **Step 2: Botón "Enviar avisos ahora"**

Crear `src/app/admin/(dashboard)/documentos/send-now-button.tsx`:

```tsx
"use client";

import { useTransition } from "react";
import { toast } from "sonner";
import { BellRinging } from "@phosphor-icons/react";
import { sendDocumentRemindersNow } from "@/app/admin/_actions/documents";

/** Corre a mano el mismo envío que hace el cron diario. No repite avisos ya enviados. */
export function SendNowButton() {
  const [pending, startTransition] = useTransition();

  const run = () =>
    startTransition(async () => {
      const result = await sendDocumentRemindersNow();
      if (!result.ok) {
        toast.error(result.error || "No se pudieron enviar los avisos");
      } else if (!result.due) {
        toast.info("No hay avisos pendientes por enviar");
      } else {
        toast.success(
          result.due === 1 ? "Se envió el aviso de 1 documento" : `Se envió el aviso de ${result.due} documentos`,
        );
      }
    });

  return (
    <button
      type="button"
      onClick={run}
      disabled={pending}
      className="pressable inline-flex h-10 items-center gap-2 rounded-full border border-mist-300 bg-white px-5 text-sm font-semibold text-mist-700 transition-colors hover:border-palm-500 hover:text-palm-800 disabled:opacity-60"
    >
      <BellRinging size={16} /> {pending ? "Enviando…" : "Enviar avisos ahora"}
    </button>
  );
}
```

- [ ] **Step 3: Página del dashboard**

Crear `src/app/admin/(dashboard)/documentos/page.tsx`:

```tsx
import Link from "next/link";
import { PencilSimple } from "@phosphor-icons/react/dist/ssr";
import { prisma } from "@/lib/prisma";
import { requireUser } from "@/lib/permissions";
import {
  todayInBogota,
  toDateOnly,
  daysUntil,
  urgencyOf,
  formatDateOnlyEs,
  daysLeftLabel,
  type Urgency,
} from "@/lib/document-reminders";
import { AdminPageHeader, AdminCard, EmptyState } from "@/components/admin/ui";
import { DeleteButton } from "@/components/admin/action-buttons";
import { deleteDocument } from "@/app/admin/_actions/documents";
import { Badge } from "@/components/ui/badge";
import { cn } from "@/lib/utils";
import { RenewButton } from "./renew-button";
import { SendNowButton } from "./send-now-button";

export const metadata = { title: "Documentos" };

const URGENCY_BADGE: Record<Urgency, "danger" | "warning" | "default" | "muted"> = {
  expired: "danger",
  critical: "danger",
  soon: "warning",
  upcoming: "default",
  ok: "muted",
};

const TILES: { key: Urgency; label: string; tone: string }[] = [
  { key: "expired", label: "Vencidos", tone: "text-red-700" },
  { key: "critical", label: "Vencen en 7 días o menos", tone: "text-red-700" },
  { key: "soon", label: "Vencen en 8 a 30 días", tone: "text-amber-700" },
  { key: "upcoming", label: "Vencen en 31 a 60 días", tone: "text-palm-800" },
  { key: "ok", label: "Al día (más de 60 días)", tone: "text-mist-700" },
];

export default async function AdminDocumentosPage({
  searchParams,
}: {
  searchParams: Promise<{ tipo?: string }>;
}) {
  await requireUser("SUPER_ADMIN");
  const { tipo } = await searchParams;

  const docs = await prisma.trackedDocument.findMany({
    orderBy: [{ expiresAt: "asc" }, { name: "asc" }],
  });

  const today = todayInBogota();
  // Ya vienen ordenados por vencimiento: los vencidos y los más próximos van primero.
  const rows = docs.map((doc) => {
    const expiresAt = toDateOnly(doc.expiresAt);
    const daysLeft = daysUntil(expiresAt, today);
    return {
      id: doc.id,
      name: doc.name,
      type: doc.type,
      notes: doc.notes,
      expiresAt,
      daysLeft,
      urgency: urgencyOf(daysLeft),
    };
  });

  const countByUrgency = (u: Urgency) => rows.filter((r) => r.urgency === u).length;

  // Por tipo: cuántos hay y cuál es el que vence primero.
  const byType = new Map<string, { count: number; next: (typeof rows)[number] }>();
  for (const row of rows) {
    const entry = byType.get(row.type);
    if (entry) entry.count += 1;
    else byType.set(row.type, { count: 1, next: row });
  }
  const types = [...byType.entries()].sort((a, b) => a[1].next.daysLeft - b[1].next.daysLeft);

  const visible = tipo ? rows.filter((r) => r.type === tipo) : rows;

  return (
    <div>
      <AdminPageHeader
        title="Documentos"
        description="Vencimientos de pólizas, licencias, contratos y permisos. Se avisa por correo a 2 meses, 1 mes, 3 semanas, 2 semanas y 1 semana."
        createHref="/admin/documentos/nuevo"
        createLabel="Nuevo documento"
      >
        <SendNowButton />
      </AdminPageHeader>

      {rows.length === 0 ? (
        <EmptyState
          title="No hay documentos"
          hint="Registra un documento con su fecha de vencimiento para recibir avisos antes de que venza."
          createHref="/admin/documentos/nuevo"
        />
      ) : (
        <div className="space-y-6">
          <div className="grid gap-3 sm:grid-cols-2 lg:grid-cols-5">
            {TILES.map((tile) => (
              <div key={tile.key} className="rounded-2xl bg-white p-5 shadow-card">
                <p className={cn("font-display text-3xl font-bold tabular-nums", tile.tone)}>
                  {countByUrgency(tile.key)}
                </p>
                <p className="mt-1 text-[13px] font-medium text-mist-600">{tile.label}</p>
              </div>
            ))}
          </div>

          <AdminCard title="Por tipo">
            <div className="flex flex-wrap gap-2">
              <TypeChip href="/admin/documentos" label="Todos" count={rows.length} active={!tipo} />
              {types.map(([type, info]) => (
                <TypeChip
                  key={type}
                  href={`/admin/documentos?tipo=${encodeURIComponent(type)}`}
                  label={type}
                  count={info.count}
                  active={tipo === type}
                />
              ))}
            </div>
            <ul className="mt-5 divide-y divide-mist-100">
              {types.map(([type, info]) => (
                <li key={type} className="flex flex-wrap items-center justify-between gap-3 py-3">
                  <div className="min-w-0">
                    <p className="font-semibold text-palm-950">{type}</p>
                    <p className="text-sm text-mist-600">
                      Próximo: {info.next.name} · {formatDateOnlyEs(info.next.expiresAt)}
                    </p>
                  </div>
                  <Badge variant={URGENCY_BADGE[info.next.urgency]}>
                    {daysLeftLabel(info.next.daysLeft)}
                  </Badge>
                </li>
              ))}
            </ul>
          </AdminCard>

          <div className="overflow-hidden rounded-2xl bg-white shadow-card">
            <div className="flex items-baseline justify-between gap-3 border-b border-mist-100 px-5 py-3">
              <h2 className="font-display text-[15px] font-bold text-palm-950">
                {tipo ? `${tipo} · por vencimiento` : "Todos · por vencimiento"}
              </h2>
              <span className="text-[12px] tabular-nums text-mist-500">
                {visible.length} {visible.length === 1 ? "documento" : "documentos"}
              </span>
            </div>
            {visible.length ? (
              <ul className="divide-y divide-mist-100">
                {visible.map((row) => (
                  <li
                    key={row.id}
                    className="flex flex-wrap items-center justify-between gap-4 px-5 py-4"
                  >
                    <div className="min-w-0">
                      <p className="font-semibold text-palm-950">{row.name}</p>
                      <p className="mt-0.5 text-sm text-mist-600">
                        {row.type} · vence el {formatDateOnlyEs(row.expiresAt)}
                      </p>
                      {row.notes ? (
                        <p className="mt-0.5 line-clamp-1 text-[13px] text-mist-500">{row.notes}</p>
                      ) : null}
                      <Badge variant={URGENCY_BADGE[row.urgency]} className="mt-1.5">
                        {daysLeftLabel(row.daysLeft)}
                      </Badge>
                    </div>
                    <div className="flex shrink-0 items-center gap-1">
                      <RenewButton id={row.id} name={row.name} expiresAt={row.expiresAt} />
                      <Link
                        href={`/admin/documentos/${row.id}`}
                        aria-label={`Editar: ${row.name}`}
                        className="pressable flex size-9 items-center justify-center rounded-full text-mist-500 hover:bg-palm-50 hover:text-palm-800"
                      >
                        <PencilSimple size={17} />
                      </Link>
                      <DeleteButton action={deleteDocument} id={row.id} name={row.name} permanent />
                    </div>
                  </li>
                ))}
              </ul>
            ) : (
              <p className="px-5 py-10 text-center text-sm text-mist-600">
                No hay documentos de este tipo.
              </p>
            )}
          </div>
        </div>
      )}
    </div>
  );
}

function TypeChip({
  href,
  label,
  count,
  active,
}: {
  href: string;
  label: string;
  count: number;
  active: boolean;
}) {
  return (
    <Link
      href={href}
      aria-current={active}
      className={cn(
        "pressable inline-flex h-9 items-center gap-2 rounded-full border px-4 text-[13px] font-semibold transition-colors",
        active
          ? "border-palm-700 bg-palm-700 text-white"
          : "border-mist-300 bg-white text-mist-700 hover:border-palm-500 hover:text-palm-800",
      )}
    >
      {label}
      <span className={cn("tabular-nums", active ? "text-white/70" : "text-mist-500")}>{count}</span>
    </Link>
  );
}
```

- [ ] **Step 4: Link en el sidebar**

En `src/components/admin/sidebar.tsx`:

1. En el import de `@phosphor-icons/react`, agregar `Certificate,` en una línea nueva después de `Envelope,`.
2. En `NAV`, dentro del grupo `section: "Sistema"`, agregar como **primer** elemento de `items` (antes de la línea de `/admin/usuarios`):

```ts
      { href: "/admin/documentos", label: "Documentos", icon: Certificate, min: "SUPER_ADMIN" },
```

- [ ] **Step 5: Typecheck, lint, tests y build**

Run: `npx tsc --noEmit`
Expected: sin salida.

Run: `npm run lint`
Expected: 0 errores.

Run: `npm test`
Expected: `# fail 0`.

Run: `npm run build`
Expected: build exitoso; la lista de rutas incluye `/admin/documentos`, `/admin/documentos/[id]`, `/admin/documentos/nuevo` y `/api/cron/document-reminders`.

- [ ] **Step 6: Verificación manual en el navegador**

Requiere el Postgres local y el `.env` de Task 3 Step 4. Run: `npm run dev`, entrar a `http://localhost:3000/admin/login` con `ADMIN_EMAIL` / `ADMIN_PASSWORD`.

Comprobar cada punto y anotar el resultado:

1. El sidebar muestra "Documentos" en "Sistema". Abre `/admin/documentos`.
2. "Nuevo documento": crear "Póliza A" tipo "Póliza" a 5 días, "Licencia B" tipo "Licencia" a 25 días, "Contrato C" tipo "Contrato" a 200 días, "Póliza D" tipo "Póliza" con fecha de ayer. Al escribir el tipo del segundo en adelante, el campo sugiere los tipos ya usados.
3. La lista queda en este orden: Póliza D (rojo, "Venció hace 1 día"), Póliza A (rojo, "Vence en 5 días"), Licencia B (ámbar), Contrato C (gris).
4. Los contadores de arriba dan 1 / 1 / 1 / 0 / 1.
5. "Por tipo": el chip "Póliza" muestra 2 y al tocarlo la lista queda solo con las dos pólizas.
6. Editar "Licencia B": cambiar el nombre, guardar, se ve el cambio.
7. Renovar "Póliza D": el diálogo no deja elegir fecha anterior al vencimiento actual; con una fecha a un año, el documento baja al final de la lista y queda gris.
8. Borrar "Contrato C": pide confirmación de borrado definitivo y desaparece.
9. "Enviar avisos ahora" sin SMTP: toast de error "El correo no está configurado (SMTP_HOST o RESEND_API_KEY)".
10. `/admin/auditoria` muestra las entradas de "Documento" (create, update, destroy).
11. Acceso: en `/admin/usuarios` crear un usuario con rol Admin, entrar con él en una ventana privada. El sidebar **no** muestra "Documentos" y abrir `/admin/documentos` a mano redirige a `/admin?error=permisos`.

Si no hay Postgres disponible: dejar este paso sin marcar y reportarlo como no verificado.

- [ ] **Step 7: Commit**

```bash
git add "src/app/admin/(dashboard)/documentos" src/components/admin/sidebar.tsx
git commit -m "feat: dashboard de documentos por vencer para super admin"
```

---

### Task 7: Variables de entorno, cron del cPanel y pasos de deploy

**Files:**
- Modify: `.env.example` (después del bloque "Correo", antes de "Motor de Prisma")
- Modify: `README.md` (tabla de roles; sección "Deploy en cPanel"; "Estructura del proyecto")

**Interfaces:**
- Consumes: ruta `/api/cron/document-reminders` (Task 3), variables `CRON_SECRET` y `DOCUMENT_REMINDER_EMAIL_TO` (Task 3), migración `20261229120000_document_reminders` (Task 2).
- Produces: documentación. Nada de código.

- [ ] **Step 1: `.env.example`**

En `.env.example`, justo después de la línea `# RESEND_API_KEY=""` y antes del bloque `# ─── Motor de Prisma (solo cPanel) ───`, agregar:

```bash

# ──────────────────── Recordatorios de documentos ────────────────────
# Secreto que debe mandar el Cron Job del cPanel al llamar
# /api/cron/document-reminders. Genera uno con: openssl rand -hex 32
# Sin esta variable el endpoint responde 503 y no se envía ningún aviso.
CRON_SECRET=""
# Opcional: correos extra que reciben los avisos (separados por coma).
# Los usuarios Super Admin activos los reciben siempre.
# DOCUMENT_REMINDER_EMAIL_TO="gerencia@palmasmall.com"
```

- [ ] **Step 2: README — tabla de roles**

En `README.md`, en la tabla de **Roles**, agregar esta fila después de `| Gestionar usuarios | ❌ | ❌ | ✅ |`:

```markdown
| Documentos y vencimientos | ❌ | ❌ | ✅ |
```

- [ ] **Step 3: README — sección de recordatorios en el deploy de cPanel**

En `README.md`, dentro de "Deploy en cPanel (palmasmall.com)":

1. En el bloque de variables del paso 7, agregar estas dos líneas después de `EMAIL_FROM / CONTACT_EMAIL_TO`:

```
CRON_SECRET                 = (openssl rand -hex 32)   ← avisos de documentos
DOCUMENT_REMINDER_EMAIL_TO  = (opcional, correos extra separados por coma)
```

2. Insertar esta sección nueva justo antes de `### Deploy típico de un fix chico`:

````markdown
### 10. Recordatorios de documentos (Cron Job)

**Admin → Documentos** (solo Super Admin) guarda documentos con fecha de vencimiento. Se envía un correo resumen cuando a un documento le faltan **2 meses, 1 mes, 3 semanas, 2 semanas y 1 semana** (60, 30, 21, 14 y 7 días). Lo reciben los Super Admin activos y los correos de `DOCUMENT_REMINDER_EMAIL_TO`.

La app no tiene un proceso en segundo plano: los avisos salen cuando algo llama al endpoint. En cPanel → **Cron Jobs** crea uno diario (`0 8 * * *`, hora del servidor):

```bash
curl -fsS -m 60 -H "Authorization: Bearer <CRON_SECRET>" https://palmasmall.com/api/cron/document-reminders >/dev/null
```

- El correo sale por el SMTP local del cPanel, por eso el cron tiene que llamar a la app del cPanel y no puede correr en Railway.
- Llamarlo de más no duplica correos: cada aviso se registra por documento, fecha de vencimiento y umbral.
- Si un día el cron no corre, el aviso sale en la siguiente corrida.
- Al **renovar** un documento (fecha nueva de vencimiento) los avisos empiezan de nuevo.
- Para probar sin esperar al cron: botón **Enviar avisos ahora** en Admin → Documentos.
- Respuestas del endpoint: `503` falta `CRON_SECRET`; `401` secreto incorrecto; `500` con `error` si no pudo enviar el correo; `200` con `{"ok":true,"due":N,"recipients":M}`.

**Primer deploy de esta función** (cambia el schema de Prisma, así que no es un "fix chico"):

1. **Migración**, desde tu máquina contra la base de Railway (el CLI de Prisma no corre en el cPanel). Usa la URL pública de Postgres de Railway (Postgres → Variables → `DATABASE_PUBLIC_URL`):
   ```bash
   DATABASE_URL="<DATABASE_PUBLIC_URL de Railway>" npx prisma migrate deploy
   ```
   Solo crea dos tablas (`TrackedDocument`, `DocumentReminderLog`); no toca las existentes, así que se puede aplicar antes de subir el código nuevo.
2. **Cliente de Prisma**: repite el paso 6 (subir `node_modules/.prisma/client` y el `.so` a `prisma-engine/`). Sin esto la app arranca con el cliente viejo y Admin → Documentos falla.
3. **Variables**: agrega `CRON_SECRET` (y `DOCUMENT_REMINDER_EMAIL_TO` si aplica).
4. Build, borrar `.next`, extraer `next-build` + `solo-cambio`, **Restart**.
5. Crea el Cron Job y prueba con **Enviar avisos ahora**.
````

- [ ] **Step 4: README — estructura del proyecto**

En el bloque "Estructura del proyecto", reemplazar la línea

```
                                Faq, NavigationMenu/Item, MediaAsset, AuditLog, ContactMessage)
```

por

```
                                Faq, NavigationMenu/Item, MediaAsset, AuditLog, ContactMessage,
                                TrackedDocument, DocumentReminderLog)
```

y la línea

```
src/app/api/…                ← auth, upload, health
```

por

```
src/app/api/…                ← auth, upload, health, cron de recordatorios de documentos
```

- [ ] **Step 5: Verificar que el README sigue bien formado**

Run: `grep -n "### 10. Recordatorios de documentos\|CRON_SECRET\|Documentos y vencimientos" README.md .env.example`
Expected: aparecen la sección 10, la fila de la tabla de roles y `CRON_SECRET` tanto en `README.md` como en `.env.example`.

- [ ] **Step 6: Commit**

```bash
git add .env.example README.md
git commit -m "docs: recordatorios de documentos, cron del cPanel y pasos de deploy"
```

---

## Verificación final (después de todas las tareas)

- [ ] `npm test` → `# fail 0`
- [ ] `npx tsc --noEmit` → sin salida
- [ ] `npm run lint` → 0 errores
- [ ] `npm run build` → exitoso
- [ ] Prueba real de correo, si hay un SMTP o `RESEND_API_KEY` de prueba: con un documento a 10 días, "Enviar avisos ahora" → llega el correo; un segundo clic → "No hay avisos pendientes por enviar".
- [ ] `git push -u origin claude/gallant-pascal-33ard6`

## Cobertura del pedido

| Requisito | Tarea |
|---|---|
| Dashboard en el admin | Task 6 |
| Lo más pronto a vencer primero | Task 6 (orden por `expiresAt`, contadores por urgencia) |
| Por tipo | Task 6 (card "Por tipo" + filtro `?tipo=`) |
| Email a 2 meses, 1 mes, 3, 2 y 1 semana | Task 1 (umbrales), Task 3 (envío + cron), Task 7 (Cron Job) |
| Solo admins con acceso completo | Task 4 (actions), Task 5 y 6 (`requireUser("SUPER_ADMIN")`, sidebar) |
| Agregar y editar | Task 4 (`upsertDocument`), Task 5 |
| Borrar | Task 4 (`deleteDocument`), Task 6 |
| Al completar, fecha nueva de vencimiento | Task 4 (`renewDocument`), Task 6 (`RenewButton`) |
| App en cPanel, DB en Railway | Task 2 (migración manual), Task 3 (endpoint para cron), Task 7 (pasos de deploy) |
