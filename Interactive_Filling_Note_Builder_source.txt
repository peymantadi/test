import React, { useMemo, useState } from "react";
import { motion } from "framer-motion";
import { Button } from "@/components/ui/button";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Textarea } from "@/components/ui/textarea";
import { Switch } from "@/components/ui/switch";
import { Separator } from "@/components/ui/separator";
import { Badge } from "@/components/ui/badge";
import { Copy, RotateCcw, Check } from "lucide-react";

// ------------------------------------------------------------
// Interactive Filling Note Builder
// ------------------------------------------------------------
// Key features
// - Header: presents for, medical history (Reviewed/Not reviewed), vitals (BP/Pulse), Tooth # and surfaces, Diagnosis
// - Anesthesia: multi-select agents; input mode toggle (Carpules or mL)
//   * Per-agent quick-add buttons in carpules; live conversion (1 carpule = 1.7 mL)
//   * Totals auto-calc (total mL + total epinephrine mg) shown in UI AND included in note
//   * Agents with non-zero amount are included even if their checkbox isn't ticked
// - Delivery: Infiltration (Maxilla/Mandible) and Mandibular block (Left/Right) — any combination
// - Procedure: isolation, caries removal, pulp status/therapy, hemostasis (Viscostat/Hemodent), retraction cord (used/removed/details)
// - Materials: multi-select (TPH Spectra shade, Fuji II, Amalgam)
// - Matrix systems: Promatrix band / Sectional matrix (+ optional wedge) / Mylar band — any combination
// - Wrap-up: complications, post-op, provider/assistant, next visit, operator note
// ------------------------------------------------------------

type Anesthetic = {
  key: string;
  label: string;
  epi: string; // description including concentration (e.g., "1:100,000 epi")
  selected: boolean;
  ml?: string;
  carpules?: string;
};

type MaterialTPH = { key: "tph"; label: string; selected: boolean; shade?: string };
type MaterialOther = { key: "fuji" | "amalgam"; label: string; selected: boolean };
type Material = MaterialTPH | MaterialOther;

function defaultState() {
  return {
    // Header
    presentsFor: "",
    medHxReviewed: true,
    bp: "",
    pulse: "",
    toothSurfaces: "",
    dxCaries: false,
    dxDefRest: false,
    dxFracture: false,

    // Anesthesia
    topicalUsed: true,
    anestheticInputMode: "carpules" as "ml" | "carpules",
    anesthetics: [
      { key: "lido", label: "Lidocaine 2%", epi: "1:100,000 epi (rarely plain)", selected: false, ml: "", carpules: "" },
      { key: "art", label: "Articaine 4%", epi: "1:100,000 epi", selected: false, ml: "", carpules: "" },
      { key: "mepi_plain", label: "Mepivacaine 3%", epi: "plain", selected: false, ml: "", carpules: "" },
      { key: "mepi_levo", label: "Mepivacaine 2%", epi: "1:20,000 levonordefrin", selected: false, ml: "", carpules: "" },
      { key: "prilo_plain", label: "Prilocaine 4%", epi: "plain (Citanest Plain)", selected: false, ml: "", carpules: "" },
      { key: "prilo_epi", label: "Prilocaine 4%", epi: "1:200,000 epi (Citanest Forte)", selected: false, ml: "", carpules: "" },
      { key: "bupi", label: "Bupivacaine 0.5%", epi: "1:200,000 epi (Marcaine)", selected: false, ml: "", carpules: "" },
    ] as Anesthetic[],
    infilMaxilla: false,
    infilMandible: false,
    blockLeftMandible: false,
    blockRightMandible: false,

    // Procedure
    isolation: "Rubber dam",
    cariesRemoval: "Complete",
    pulpStatus: "Normal",
    pulpTherapyType: "None" as "None" | "Indirect" | "Direct",
    pulpTherapyMaterial: "Lime-Lite",
    hemoViscostat: false,
    hemoHemodent: false,
    cordUsed: false,
    cordRemoved: false,
    cordDetails: "",
    useDesens: false,
    bondingDone: true,

    // Materials
    materials: [
      { key: "tph", label: "TPH Spectra", selected: true, shade: "" },
      { key: "fuji", label: "Fuji II", selected: false },
      { key: "amalgam", label: "Amalgam", selected: false },
    ] as Material[],

    // Matrix systems
    msPromatrix: false,
    msSectional: false,
    sectionalWedgeUsed: false,
    msMylar: false,

    // Wrap-up
    complications: "None",
    postOp:
      "Patient was advised that mild sensitivity to hot, cold, or pressure may occur after today’s filling. They were instructed to avoid chewing on the treated side until numbness resolves and to return if the bite feels high or if discomfort persists.",
    nextVisit: "",
    operatorNote: "",

    // Staff
    doctorName: "",
    assistantName: "",
  };
}

// Helpers for epi math
function epiPerMl(epi: string | null | undefined): number {
  if (!epi) return 0;
  const s = epi.toLowerCase();
  if (s.includes("levonordefrin")) return 0; // not epinephrine
  if (s.includes("1:100,000")) return 0.01; // mg/mL
  if (s.includes("1:200,000")) return 0.005; // mg/mL
  return 0;
}

function toMl(a: Anesthetic, mode: "ml" | "carpules"): number {
  const carp = parseFloat(a.carpules || "0");
  const ml = parseFloat(a.ml || "0");
  if (mode === "carpules") return (Number.isFinite(carp) ? carp : 0) * 1.7;
  return Number.isFinite(ml) ? ml : 0;
}

function hasAmt(a: Anesthetic, mode: "ml" | "carpules"): boolean {
  return toMl(a, mode) > 0.0001;
}

function sumVolumesMl(items: Anesthetic[], mode: "ml" | "carpules"): number {
  return items.reduce((acc, a) => acc + ((a.selected || hasAmt(a, mode)) ? toMl(a, mode) : 0), 0);
}

function sumEpiMg(items: Anesthetic[], mode: "ml" | "carpules"): number {
  return items.reduce((acc, a) => acc + ((a.selected || hasAmt(a, mode)) ? toMl(a, mode) * epiPerMl(a.epi) : 0), 0);
}

function fmt(n: number, digits = 3) {
  return Number.isFinite(n)
    ? n.toFixed(digits).replace(/\.0+$/, "").replace(/(\.[0-9]*?)0+$/, "$1")
    : "0";
}

function buildNote(state: ReturnType<typeof defaultState>): string {
  const dxParts: string[] = [];
  if (state.dxCaries) dxParts.push("Caries");
  if (state.dxDefRest) dxParts.push("Defective restoration");
  if (state.dxFracture) dxParts.push("Fracture");

  const lines: string[] = [];
  lines.push(`Patient presents for: ${state.presentsFor || "___"}`);
  lines.push(`Medical history: ${state.medHxReviewed ? "Reviewed" : "Not reviewed"}`);
  lines.push(`Patient’s vitals: BP: ${state.bp || "___"} / Pulse: ${state.pulse || "___"}`);
  lines.push(`Tooth # and surfaces: ${state.toothSurfaces || "___"}`);
  lines.push(`Diagnosis: ${dxParts.length ? dxParts.join(" / ") : "___"}`);
  lines.push("");
  lines.push("Anesthesia:");
  lines.push(`- Topical: ${state.topicalUsed ? "20% Benzocaine" : "Not used"}`);

  const selectedAnesth = state.anesthetics.filter((a) => a.selected || hasAmt(a, state.anestheticInputMode));
  if (selectedAnesth.length) {
    lines.push("- Local anesthetics:");
    selectedAnesth.forEach((a) => {
      const mlVal = toMl(a, state.anestheticInputMode);
      const carp = parseFloat(a.carpules || "0");
      const lineAmount = state.anestheticInputMode === "carpules" && carp > 0
        ? `${carp} carpule${carp === 1 ? "" : "s"} (${mlVal.toFixed(2)} mL)`
        : `${(parseFloat(a.ml || "0") || 0).toFixed(2)} mL`;
      lines.push(`  • ${a.label}${a.epi ? " (" + a.epi + ")" : ""} — ${lineAmount}`);
    });
  } else {
    lines.push("- Local anesthetics: None selected");
  }

  const totalMl = sumVolumesMl(state.anesthetics, state.anestheticInputMode);
  const totalEpiMg = sumEpiMg(state.anesthetics, state.anestheticInputMode);
  lines.push(`- Total local anesthetic volume: ${fmt(totalMl, 2)} mL`);
  lines.push(`- Total epinephrine: ${fmt(totalEpiMg, 3)} mg`);

  const deliveryParts: string[] = [];
  if (state.infilMaxilla) deliveryParts.push("Infiltration (Maxilla)");
  if (state.infilMandible) deliveryParts.push("Infiltration (Mandible)");
  if (state.blockLeftMandible) deliveryParts.push("Mandibular block (Left)");
  if (state.blockRightMandible) deliveryParts.push("Mandibular block (Right)");
  lines.push(`- Delivery: ${deliveryParts.length ? deliveryParts.join(" / ") : "___"}`);
  lines.push("");

  lines.push("Procedure:");
  lines.push(`- Isolation: ${state.isolation}`);
  lines.push(`- Caries removal: ${state.cariesRemoval}`);
  lines.push(`- Pulp status: ${state.pulpStatus}`);
  if (state.pulpTherapyType !== "None") {
    lines.push(`- Pulp therapy: ${state.pulpTherapyType === "Indirect" ? "Indirect pulp cap" : "Direct pulp cap"} → ${state.pulpTherapyMaterial}`);
  } else {
    lines.push(`- Pulp therapy: None`);
  }
  const hemo: string[] = [];
  if (state.hemoViscostat) hemo.push("Viscostat");
  if (state.hemoHemodent) hemo.push("Hemodent");
  lines.push(`- Hemostasis: ${hemo.length ? hemo.join(" / ") : "None"}`);

  if (state.cordUsed) {
    const detail = state.cordDetails?.trim() ? ` (${state.cordDetails.trim()})` : "";
    lines.push(`- Retraction cord: Used${detail} (removed at end: ${state.cordRemoved ? "Yes" : "No"})`);
  } else {
    lines.push(`- Retraction cord: None`);
  }

  lines.push(`- Etch: 37% Phosphoric acid`);
  if (state.useDesens) lines.push(`- Desensitizing agent: Calm-It`);
  if (state.bondingDone) lines.push(`- Bonding: Applied & cured`);

  const selectedMats = state.materials.filter((m) => m.selected);
  const matText = selectedMats.length
    ? selectedMats.map((m) => (m.key === "tph" ? `TPH Spectra (shade: ${(m as MaterialTPH).shade || "___"})` : m.label)).join(" / ")
    : "___";
  lines.push(`- Restorative material: ${matText}`);
  {
    const systems: string[] = [];
    if (state.msPromatrix) systems.push("Promatrix band");
    if (state.msSectional) systems.push(`Sectional matrix${state.sectionalWedgeUsed ? " (with wedge)" : ""}`);
    if (state.msMylar) systems.push("Mylar band");
    lines.push(`- Matrix systems: ${systems.length ? systems.join(" / ") : "None"}`);
  }
  lines.push(`- Final restoration: Contoured, occlusion checked, contact checked, polished`);
  lines.push("");

  lines.push(`Complications: ${state.complications || "None"}`);
  lines.push("");
  lines.push(`Post-Op Instructions: ${state.postOp}`);
  lines.push("");
  lines.push(`Provider: Dr. ${state.doctorName || "___"}`);
  lines.push(`Assistant: ${state.assistantName || "___"}`);
  lines.push("");
  lines.push(`Next Visit: ${state.nextVisit || "___"}`);
  lines.push("");
  lines.push(`Operator Note: ${state.operatorNote || "___"}`);

  return lines.join("\n");
}

export default function FillingNoteBuilder() {
  const [state, setState] = useState(defaultState());
  const [copied, setCopied] = useState(false);
  const [copyError, setCopyError] = useState<string>("");
  const [testResults, setTestResults] = useState<{ name: string; pass: boolean; details?: string }[] | null>(null);
  const [showPreview, setShowPreview] = useState(false);

  const note = useMemo(() => buildNote(state), [state]);

  const totalMl = useMemo(() => state.anesthetics.reduce((acc, a) => {
    const ml = state.anestheticInputMode === "carpules" ? ((parseFloat(a.carpules || "0") || 0) * 1.7) : (parseFloat(a.ml || "0") || 0);
    return acc + ((a.selected || ml > 0.0001) ? ml : 0);
  }, 0), [state.anesthetics, state.anestheticInputMode]);

  const totalEpiMg = useMemo(() => state.anesthetics.reduce((acc, a) => {
    const ml = state.anestheticInputMode === "carpules" ? ((parseFloat(a.carpules || "0") || 0) * 1.7) : (parseFloat(a.ml || "0") || 0);
    return acc + ((a.selected || ml > 0.0001) ? ml * epiPerMl(a.epi) : 0);
  }, 0), [state.anesthetics, state.anestheticInputMode]);

  const setField = (k: keyof typeof state, v: any) => setState((s) => ({ ...s, [k]: v }));

  async function tryClipboardWrite(text: string): Promise<boolean> {
    try {
      if (typeof navigator !== 'undefined' && navigator.clipboard && window.isSecureContext) {
        await navigator.clipboard.writeText(text);
        return true;
      }
    } catch (_) {}
    try {
      const ta = document.createElement('textarea');
      ta.value = text;
      ta.style.position = 'fixed';
      ta.style.left = '-9999px';
      ta.style.top = '0';
      document.body.appendChild(ta);
      ta.focus();
      ta.select();
      const ok = document.execCommand('copy');
      document.body.removeChild(ta);
      return ok;
    } catch (_) {
      return false;
    }
  }

  async function copyToClipboard() {
    setCopyError("");
    const ok = await tryClipboardWrite(note);
    if (ok) {
      setCopied(true);
      setTimeout(() => setCopied(false), 2000);
    } else {
      setCopied(false);
      setCopyError("Clipboard is blocked in this environment. Use Download .txt or manually copy.");
    }
  }

  function downloadNote() {
    const blob = new Blob([note], { type: 'text/plain;charset=utf-8' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = 'filling-note.txt';
    document.body.appendChild(a);
    a.click();
    document.body.removeChild(a);
    URL.revokeObjectURL(url);
  }

  function resetAll() {
    setState(defaultState());
    setTestResults(null);
    setCopyError("");
    setCopied(false);
  }

  function runTests() {
    const cases: { name: string; run: () => { pass: boolean; details?: string } }[] = [];

    cases.push({
      name: "Delivery supports infiltration + block with arch",
      run: () => {
        const sample = { ...defaultState(), deliveryInfiltration: true, deliveryBlock: true, infiltrationArch: "Maxilla" } as any;
        const built = buildNote(sample);
        const ok = built.includes("Delivery: Infiltration (Maxilla) / Block");
        return { pass: ok, details: ok ? "Both methods + arch present" : built };
      },
    });

    cases.push({
      name: "Matrix line closes correctly",
      run: () => {
        const sample = { ...defaultState(), matrixUsed: true } as any;
        const built = buildNote(sample);
        const hasMatrix = built.includes("Matrix system & wedge: Yes");
        return { pass: hasMatrix, details: hasMatrix ? "Found expected line" : "Missing or malformed matrix line" };
      },
    });

    cases.push({
      name: "Multiple anesthetics with mL are listed",
      run: () => {
        const sample = defaultState() as any;
        sample.anestheticInputMode = "ml";
        sample.anesthetics = sample.anesthetics.map((a: any) => {
          if (a.key === "lido") return { ...a, selected: true, ml: "1.7" };
          if (a.key === "mepi_plain") return { ...a, selected: true, ml: "1.5" };
          return a;
        });
        const built = buildNote(sample);
        const ok = built.includes("Lidocaine 2%") && built.includes("1.7 mL") && built.includes("Mepivacaine 3%") && built.includes("1.5 mL");
        return { pass: ok, details: ok ? "Both anesthetics present" : "Expected anesthetics not present" };
      },
    });

    cases.push({
      name: "Multiple restorative materials with shade",
      run: () => {
        const sample = defaultState() as any;
        sample.materials = sample.materials.map((m: any) => {
          if (m.key === "tph") return { ...m, selected: true, shade: "A2" };
          if (m.key === "fuji") return { ...m, selected: true };
          return m;
        });
        const built = buildNote(sample);
        const ok = built.includes("TPH Spectra (shade: A2) / Fuji II");
        return { pass: ok, details: ok ? "Materials line formatted correctly" : "Materials line missing/incorrect" };
      },
    });

    cases.push({
      name: "Default placeholders",
      run: () => {
        const sample = defaultState();
        const built = buildNote(sample);
        const ok = built.includes("Patient presents for: ___") && built.includes("Tooth # and surfaces: ___");
        return { pass: ok, details: ok ? "Placeholders present" : "Placeholders missing" };
      },
    });

    cases.push({
      name: "Infiltration-only delivery formatting",
      run: () => {
        const sample = { ...defaultState(), deliveryInfiltration: true, deliveryBlock: false, infiltrationArch: "Mandible" } as any;
        const built = buildNote(sample);
        const ok = built.includes("Delivery: Infiltration (Mandible)") && !built.includes("/ Block");
        return { pass: ok, details: ok ? "Correct infiltration-only line" : built };
      },
    });

    cases.push({
      name: "No anesthetics selected placeholder",
      run: () => {
        const sample = defaultState() as any;
        sample.anesthetics = sample.anesthetics.map((a: any) => ({ ...a, selected: false, ml: "" }));
        const built = buildNote(sample);
        const ok = built.includes("- Local anesthetics: None selected");
        return { pass: ok, details: ok ? "Placeholder present" : built };
      },
    });

    cases.push({
      name: "Hemostasis selection (both)",
      run: () => {
        const sample = { ...defaultState(), hemoViscostat: true, hemoHemodent: true } as any;
        const built = buildNote(sample);
        const ok = built.includes("- Hemostasis: Viscostat / Hemodent");
        return { pass: ok, details: ok ? "Both listed" : built };
      },
    });

    cases.push({
      name: "Hemostasis selection (none)",
      run: () => {
        const built = buildNote(defaultState());
        const ok = built.includes("- Hemostasis: None");
        return { pass: ok, details: ok ? "None placeholder" : built };
      },
    });

    cases.push({
      name: "Retraction cord used and removed",
      run: () => {
        const sample = { ...defaultState(), cordUsed: true, cordRemoved: true, cordDetails: "#14 facial" } as any;
        const built = buildNote(sample);
        const ok = built.includes("- Retraction cord: Used (#14 facial) (removed at end: Yes)");
        return { pass: ok, details: ok ? "Cord line correct" : built };
      },
    });

    cases.push({
      name: "Retraction cord none",
      run: () => {
        const built = buildNote(defaultState());
        const ok = built.includes("- Retraction cord: None");
        return { pass: ok, details: ok ? "Cord none placeholder" : built };
      },
    });

    cases.push({
      name: "Totals calculation (mL + epinephrine)",
      run: () => {
        const sample = defaultState() as any;
        sample.anestheticInputMode = "ml";
        sample.anesthetics = sample.anesthetics.map((a: any) => {
          if (a.key === "lido") return { ...a, selected: true, ml: "1.7" }; // 0.017 mg epi
          if (a.key === "prilo_epi") return { ...a, selected: true, ml: "1.8" }; // 0.009 mg epi
          if (a.key === "mepi_levo") return { ...a, selected: true, ml: "1.4" }; // levonordefrin ignored
          return a;
        });
        const built = buildNote(sample);
        const mlOk = built.includes("Total local anesthetic volume: 4.9 mL");
        const epiOk = built.includes("Total epinephrine: 0.026 mg");
        return { pass: mlOk && epiOk, details: mlOk && epiOk ? "Totals correct" : built };
      },
    });

    cases.push({
      name: "Totals appear when zero",
      run: () => {
        const built = buildNote(defaultState());
        const hasMl = built.includes("Total local anesthetic volume");
        const hasEpi = built.includes("Total epinephrine");
        return { pass: hasMl && hasEpi, details: built };
      },
    });

    cases.push({
      name: "Carpules mode conversion",
      run: () => {
        const sample = defaultState() as any;
        sample.anestheticInputMode = "carpules";
        sample.anesthetics = sample.anesthetics.map((a: any) => {
          if (a.key === "lido") return { ...a, selected: true, carpules: "1" }; // 1.7 mL
          if (a.key === "prilo_epi") return { ...a, selected: true, carpules: "0.5" }; // 0.85 mL
          return a;
        });
        const built = buildNote(sample);
        const lineOk = built.includes("1 carpule (1.70 mL)") || built.includes("1 carpule (1.7 mL)");
        const totalMlOk = built.includes("Total local anesthetic volume: 2.55 mL");
        const epiOk = built.includes("Total epinephrine:");
        return { pass: lineOk && totalMlOk && epiOk, details: built };
      },
    });

    cases.push({
      name: "Carpules counted without explicit selection",
      run: () => {
        const sample = defaultState() as any;
        sample.anestheticInputMode = "carpules";
        sample.anesthetics = sample.anesthetics.map((a: any) => {
          if (a.key === "lido") return { ...a, selected: false, carpules: "2" }; // 3.4 mL
          return a;
        });
        const built = buildNote(sample);
        const totalMlOk = built.includes("Total local anesthetic volume: 3.40 mL") || built.includes("Total local anesthetic volume: 3.4 mL");
        const lineOk = built.includes("2 carpule (3.40 mL)") || built.includes("2 carpule (3.4 mL)") || built.includes("2 carpules (3.40 mL)");
        return { pass: totalMlOk && lineOk, details: built };
      },
    });

    cases.push({
      name: "Provider/Assistant lines present",
      run: () => {
        const sample = { ...defaultState(), doctorName: "Smith", assistantName: "Lopez", nextVisit: "check occlusion" } as any;
        const built = buildNote(sample);
        const providerOk = built.includes("Provider: Dr. Smith");
        const assistantOk = built.includes("Assistant: Lopez");
        const idxProv = built.indexOf("Provider:");
        const idxNext = built.indexOf("Next Visit:");
        return { pass: providerOk && assistantOk && idxProv !== -1 && idxNext !== -1 && idxProv < idxNext, details: built };
      },
    });

    const results = cases.map((c) => ({ name: c.name, ...c.run() }));
    setTestResults(results);
  }

  return (
    <div className="p-4 md:p-8 max-w-6xl mx-auto space-y-6">
      <motion.h1 initial={{ opacity: 0, y: -6 }} animate={{ opacity: 1, y: 0 }} className="text-2xl font-semibold">
        Interactive Filling Note Builder
      </motion.h1>

      {/* Header */}
      <Card className="rounded-2xl shadow-sm">
        <CardHeader className="py-4"><CardTitle className="text-lg">Header</CardTitle></CardHeader>
        <CardContent className="grid gap-4 md:grid-cols-2">
          <div className="space-y-2">
            <Label>Patient presents for</Label>
            <Input value={state.presentsFor} onChange={(e) => setField("presentsFor", e.target.value)} placeholder="e.g., composite filling for #14-O" />
          </div>
          <div className="flex items-center justify-between border rounded-xl p-3">
            <div>
              <Label className="mb-1 block">Medical history</Label>
              <div className="text-sm text-muted-foreground">Reviewed / Not reviewed</div>
            </div>
            <div className="flex items-center gap-2">
              <Badge variant={state.medHxReviewed ? "default" : "secondary"}>{state.medHxReviewed ? "Reviewed" : "Not reviewed"}</Badge>
              <Switch checked={state.medHxReviewed} onCheckedChange={(v) => setField("medHxReviewed", v)} />
            </div>
          </div>
          <div className="space-y-2">
            <Label>Patient’s vitals</Label>
            <div className="grid grid-cols-2 gap-2">
              <Input value={state.bp} onChange={(e) => setField("bp", e.target.value)} placeholder="BP e.g., 120/78" />
              <Input value={state.pulse} onChange={(e) => setField("pulse", e.target.value)} placeholder="Pulse e.g., 72" />
            </div>
          </div>
          <div className="space-y-2">
            <Label>Tooth # and surfaces</Label>
            <Input value={state.toothSurfaces} onChange={(e) => setField("toothSurfaces", e.target.value)} placeholder="e.g., #14 MO" />
          </div>
          <div className="space-y-2 md:col-span-2">
            <Label>Diagnosis</Label>
            <div className="flex flex-wrap gap-3">
              <label className="flex items-center gap-2"><input type="checkbox" checked={state.dxCaries} onChange={(e)=>setField("dxCaries", e.target.checked)} /> Caries</label>
              <label className="flex items-center gap-2"><input type="checkbox" checked={state.dxDefRest} onChange={(e)=>setField("dxDefRest", e.target.checked)} /> Defective restoration</label>
              <label className="flex items-center gap-2"><input type="checkbox" checked={state.dxFracture} onChange={(e)=>setField("dxFracture", e.target.checked)} /> Fracture</label>
            </div>
          </div>
        </CardContent>
      </Card>

      {/* Anesthesia */}
      <Card className="rounded-2xl shadow-sm">
        <CardHeader className="py-4"><CardTitle className="text-lg">Anesthesia</CardTitle></CardHeader>
        <CardContent className="grid gap-4">
          <div className="flex items-center justify-between border rounded-xl p-3">
            <div>
              <Label className="mb-1 block">Topical</Label>
              <div className="text-sm text-muted-foreground">20% Benzocaine</div>
            </div>
            <div className="flex items-center gap-2">
              <Badge variant={state.topicalUsed ? "default" : "secondary"}>{state.topicalUsed ? "Used" : "Not used"}</Badge>
              <Switch checked={state.topicalUsed} onCheckedChange={(v) => setField("topicalUsed", v)} />
            </div>
          </div>

          <div className="space-y-3">
            <div className="flex items-center justify-between">
              <Label>Select local anesthetics & enter amount</Label>
              <div className="flex items-center gap-2 text-sm">
                <span>Input:</span>
                <label className="flex items-center gap-1">
                  <input type="radio" name="anes-mode" checked={state.anestheticInputMode === 'carpules'} onChange={()=>setField('anestheticInputMode','carpules')} /> Carpules
                </label>
                <label className="flex items-center gap-1">
                  <input type="radio" name="anes-mode" checked={state.anestheticInputMode === 'ml'} onChange={()=>setField('anestheticInputMode','ml')} /> mL
                </label>
              </div>
            </div>
            <div className="space-y-2">
              {state.anesthetics.map((a, idx) => (
                <div key={a.key} className="flex items-center gap-3 border rounded-xl p-3">
                  <input
                    type="checkbox"
                    checked={a.selected}
                    onChange={(e) => {
                      const next = state.anesthetics.slice();
                      next[idx] = { ...a, selected: e.target.checked };
                      setField("anesthetics", next);
                    }}
                  />
                  <div className="flex-1">
                    <div className="text-sm font-medium">{a.label}</div>
                    <div className="text-xs text-muted-foreground">{a.epi}</div>
                  </div>
                  <div className="flex items-center gap-3">
                    {state.anestheticInputMode === 'carpules' ? (
                      <>
                        <div className="flex items-center gap-2">
                          <Label className="text-xs">Carpules</Label>
                          <Input
                            className="w-24"
                            placeholder="e.g., 1"
                            value={a.carpules}
                            onChange={(e) => {
                              const next = state.anesthetics.slice();
                              next[idx] = { ...a, carpules: e.target.value };
                              setField("anesthetics", next);
                            }}
                          />
                          <button
                            type="button"
                            className="border rounded-md px-2 py-1 text-xs"
                            onClick={() => {
                              const cur = parseFloat(a.carpules || "0") || 0;
                              const nextVal = (cur + 1).toString();
                              const next = state.anesthetics.slice();
                              next[idx] = { ...a, carpules: nextVal };
                              setField("anesthetics", next);
                            }}
                            aria-label="Add 1 carpule"
                          >
                            +1
                          </button>
                          <button
                            type="button"
                            className="border rounded-md px-2 py-1 text-xs"
                            onClick={() => {
                              const cur = parseFloat(a.carpules || "0") || 0;
                              const nextVal = (cur + 2).toString();
                              const next = state.anesthetics.slice();
                              next[idx] = { ...a, carpules: nextVal };
                              setField("anesthetics", next);
                            }}
                            aria-label="Add 2 carpules"
                          >
                            +2
                          </button>
                          <button
                            type="button"
                            className="border rounded-md px-2 py-1 text-xs"
                            onClick={() => {
                              const cur = parseFloat(a.carpules || "0") || 0;
                              const nextVal = Math.max(0, cur - 1).toString();
                              const next = state.anesthetics.slice();
                              next[idx] = { ...a, carpules: nextVal };
                              setField("anesthetics", next);
                            }}
                            aria-label="Subtract 1 carpule"
                            disabled={(parseFloat(a.carpules || "0") || 0) <= 0}
                          >
                            -1
                          </button>
                          <button
                            type="button"
                            className="border rounded-md px-2 py-1 text-xs"
                            onClick={() => {
                              const next = state.anesthetics.slice();
                              next[idx] = { ...a, carpules: "0" };
                              setField("anesthetics", next);
                            }}
                            aria-label="Clear carpules to 0"
                          >
                            Clear
                          </button>
                        </div>
                        <div className="text-xs text-muted-foreground">≈ {((parseFloat(a.carpules||'0')||0)*1.7).toFixed(2)} mL</div>
                      </>
                    ) : (
                      <div className="flex items-center gap-2">
                        <Label className="text-xs">mL</Label>
                        <Input
                          className="w-24"
                          placeholder="e.g., 1.7"
                          value={a.ml}
                          onChange={(e) => {
                            const next = state.anesthetics.slice();
                            next[idx] = { ...a, ml: e.target.value };
                            setField("anesthetics", next);
                          }}
                        />
                      </div>
                    )}
                  </div>
                </div>
              ))}
            </div>
          </div>

          {/* Totals display */}
          <div className="grid grid-cols-1 md:grid-cols-2 gap-3">
            <div className="border rounded-xl p-3">
              <div className="text-sm font-medium">Total local anesthetic volume</div>
              <div className="text-lg">{Number.isFinite(totalMl) ? totalMl.toFixed(2) : "0.00"} mL</div>
            </div>
            <div className="border rounded-xl p-3">
              <div className="text-sm font-medium">Total epinephrine</div>
              <div className="text-lg">{Number.isFinite(totalEpiMg) ? totalEpiMg.toFixed(3) : "0.000"} mg</div>
            </div>
          </div>

          <div className="space-y-2">
            <Label>Delivery</Label>
            <div className="flex flex-col gap-2">
              <div className="flex flex-wrap gap-4">
                <label className="flex items-center gap-2">
                  <input type="checkbox" checked={state.infilMaxilla} onChange={(e)=>setField("infilMaxilla", e.target.checked)} />
                  Infiltration (Maxilla)
                </label>
                <label className="flex items-center gap-2">
                  <input type="checkbox" checked={state.infilMandible} onChange={(e)=>setField("infilMandible", e.target.checked)} />
                  Infiltration (Mandible)
                </label>
                <label className="flex items-center gap-2">
                  <input type="checkbox" checked={state.blockLeftMandible} onChange={(e)=>setField("blockLeftMandible", e.target.checked)} />
                  Mandibular block (Left)
                </label>
                <label className="flex items-center gap-2">
                  <input type="checkbox" checked={state.blockRightMandible} onChange={(e)=>setField("blockRightMandible", e.target.checked)} />
                  Mandibular block (Right)
                </label>
              </div>
            </div>
          </div>
        </CardContent>
      </Card>

      {/* Procedure */}
      <Card className="rounded-2xl shadow-sm">
        <CardHeader className="py-4"><CardTitle className="text-lg">Procedure</CardTitle></CardHeader>
        <CardContent className="grid gap-4 md:grid-cols-2">
          <div className="space-y-2">
            <Label>Isolation</Label>
            <select className="w-full border rounded-md h-10 px-3" value={state.isolation} onChange={(e)=>setField("isolation", e.target.value)}>
              <option>Rubber dam</option>
              <option>Cotton rolls</option>
            </select>
          </div>
          <div className="space-y-2">
            <Label>Caries removal</Label>
            <select className="w-full border rounded-md h-10 px-3" value={state.cariesRemoval} onChange={(e)=>setField("cariesRemoval", e.target.value)}>
              <option>Complete</option>
              <option>Partial</option>
            </select>
          </div>
          <div className="space-y-2">
            <Label>Pulp status</Label>
            <select className="w-full border rounded-md h-10 px-3" value={state.pulpStatus} onChange={(e)=>setField("pulpStatus", e.target.value)}>
              <option>Normal</option>
              <option>Near exposure</option>
              <option>Small exposure</option>
            </select>
          </div>
          <div className="space-y-2">
            <Label>Pulp therapy</Label>
            <select className="w-full border rounded-md h-10 px-3" value={state.pulpTherapyType} onChange={(e)=>setField("pulpTherapyType", e.target.value)}>
              <option>None</option>
              <option>Indirect</option>
              <option>Direct</option>
            </select>
            {state.pulpTherapyType !== "None" && (
              <div className="mt-2">
                <Label className="text-sm">Material</Label>
                <select className="w-full border rounded-md h-10 px-3" value={state.pulpTherapyMaterial} onChange={(e)=>setField("pulpTherapyMaterial", e.target.value)}>
                  <option>Lime-Lite</option>
                  <option>Biodentine</option>
                </select>
              </div>
            )}
          </div>

          {/* Hemostasis agents */}
          <div className="flex items-center justify-between border rounded-xl p-3">
            <div>
              <Label className="mb-1 block">Hemostasis agents</Label>
              <div className="text-xs text-muted-foreground">Select all that apply</div>
            </div>
            <div className="flex items-center gap-4">
              <label className="flex items-center gap-2 text-sm">
                <input type="checkbox" checked={state.hemoViscostat} onChange={(e)=>setField("hemoViscostat", e.target.checked)} />
                Viscostat
              </label>
              <label className="flex items-center gap-2 text-sm">
                <input type="checkbox" checked={state.hemoHemodent} onChange={(e)=>setField("hemoHemodent", e.target.checked)} />
                Hemodent
              </label>
            </div>
          </div>

          {/* Retraction cord */}
          <div className="flex items-center justify-between border rounded-xl p-3">
            <div>
              <Label className="mb-1 block">Retraction cord</Label>
              <div className="text-xs text-muted-foreground">Optional — indicate if used and if removed at end</div>
            </div>
            <div className="flex items-center gap-4">
              <label className="flex items-center gap-2 text-sm">
                <input type="checkbox" checked={state.cordUsed} onChange={(e)=>setField("cordUsed", e.target.checked)} />
                Used
              </label>
              {state.cordUsed && (
                <>
                  <label className="flex items-center gap-2 text-sm">
                    <input type="checkbox" checked={state.cordRemoved} onChange={(e)=>setField("cordRemoved", e.target.checked)} />
                    Removed at end
                  </label>
                  <div className="flex items-center gap-2">
                    <Label className="text-xs">Details</Label>
                    <Input className="w-56" value={state.cordDetails} onChange={(e)=>setField("cordDetails", e.target.value)} placeholder="# and area, size, etc." />
                  </div>
                </>
              )}
            </div>
          </div>

          <div className="flex items-center justify-between border rounded-xl p-3">
            <div>
              <Label className="mb-1 block">Desensitizing agent</Label>
              <div className="text-sm text-muted-foreground">Calm-It</div>
            </div>
            <div className="flex items-center gap-2">
              <Badge variant={state.useDesens ? "default" : "secondary"}>{state.useDesens ? "Added" : "Not added"}</Badge>
              <Switch checked={state.useDesens} onCheckedChange={(v)=>setField("useDesens", v)} />
            </div>
          </div>

          <div className="flex items-center justify-between border rounded-xl p-3">
            <div>
              <Label className="mb-1 block">Bonding</Label>
              <div className="text-sm text-muted-foreground">Applied & cured</div>
            </div>
            <div className="flex items-center gap-2">
              <Badge variant={state.bondingDone ? "default" : "secondary"}>{state.bondingDone ? "Done" : "Not done"}</Badge>
              <Switch checked={state.bondingDone} onCheckedChange={(v)=>setField("bondingDone", v)} />
            </div>
          </div>

          {/* Restorative materials multi-select */}
          <div className="space-y-2 md:col-span-2">
            <Label>Restorative materials (select all that apply)</Label>
            <div className="space-y-2">
              {state.materials.map((m, idx) => (
                <div key={m.key} className="flex items-center gap-3 border rounded-xl p-3">
                  <input
                    type="checkbox"
                    checked={m.selected}
                    onChange={(e) => {
                      const next = state.materials.slice();
                      next[idx] = { ...m, selected: e.target.checked } as Material;
                      setField("materials", next);
                    }}
                  />
                  <div className="flex-1">
                    <div className="text-sm font-medium">{m.label}</div>
                    {m.key === "tph" && m.selected and (
                      <div className="mt-2 flex items-center gap-2">
                        <Label className="text-xs">Shade</Label>
                        <Input
                          className="w-28"
                          value={(m as MaterialTPH).shade || ""}
                          onChange={(e) => {
                            const next = state.materials.slice();
                            next[idx] = { ...(m as MaterialTPH), shade: e.target.value } as Material;
                            setField("materials", next);
                          }}
                          placeholder="e.g., A2"
                        />
                      </div>
                    )}
                  </div>
                </div>
              ))}
            </div>
          </div>

          <div className="flex items-center justify_between border rounded-xl p-3 md:col-span-2">
            <div>
              <Label className="mb-1 block">Matrix systems</Label>
              <div className="text-xs text-muted-foreground">Select any that were used</div>
            </div>
            <div className="flex flex-col gap-2">
              <div className="flex items-center gap-4">
                <label className="flex items-center gap-2 text-sm">
                  <input type="checkbox" checked={state.msPromatrix} onChange={(e)=>setField("msPromatrix", e.target.checked)} />
                  Promatrix band
                </label>
                <label className="flex items-center gap-2 text-sm">
                  <input type="checkbox" checked={state.msSectional} onChange={(e)=>setField("msSectional", e.target.checked)} />
                  Sectional matrix
                </label>
                <label className="flex items-center gap-2 text-sm">
                  <input type="checkbox" checked={state.msMylar} onChange={(e)=>setField("msMylar", e.target.checked)} />
                  Mylar band
                </label>
              </div>
              {state.msSectional and (
                <label className="flex items-center gap-2 text-sm self-end">
                  <input type="checkbox" checked={state.sectionalWedgeUsed} onChange={(e)=>setField("sectionalWedgeUsed", e.target.checked)} />
                  Wedge used
                </label>
              )}
            </div>
          </div>

          <div className="text-sm text-muted-foreground md:col-span-2">
            <Separator className="my-2" />
            Final restoration: Contoured, occlusion checked, contact checked, polished
          </div>
        </CardContent>
      </Card>

      {/* Wrap-up */}
      <Card className="rounded-2xl shadow-sm">
        <CardHeader className="py-4"><CardTitle className="text-lg">Wrap-up</CardTitle></CardHeader>
        <CardContent className="grid gap-4">
          <div className="space-y-2">
            <Label>Complications</Label>
            <Input value={state.complications} onChange={(e)=>setField("complications", e.target.value)} placeholder="None / Other" />
          </div>
          <div className="space-y-2">
            <Label>Post-Op Instructions</Label>
            <Textarea value={state.postOp} onChange={(e)=>setField("postOp", e.target.value)} rows={3} />
          </div>
          <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div className="space-y-2">
              <Label>Doctor</Label>
              <Input value={state.doctorName} onChange={(e)=>setField("doctorName", e.target.value)} placeholder="Dr. Smith" />
            </div>
            <div className="space-y-2">
              <Label>Assistant</Label>
              <Input value={state.assistantName} onChange={(e)=>setField("assistantName", e.target.value)} placeholder="e.g., Jane Doe" />
            </div>
          </div>
          <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div className="space-y-2">
              <Label>Next Visit</Label>
              <Input value={state.nextVisit} onChange={(e)=>setField("nextVisit", e.target.value)} placeholder="e.g., crown prep #14 in 2 weeks" />
            </div>
            <div className="space-y-2">
              <Label>Operator Note</Label>
              <Input value={state.operatorNote} onChange={(e)=>setField("operatorNote", e.target.value)} placeholder="Add any additional details" />
            </div>
          </div>
          <div className="space-y-2">
            <Label>Generated Note</Label>
            <Textarea className="font-mono" value={note} readOnly rows={16} />
          </div>
          {copyError and (
            <div className="text-xs text-red-600">{copyError}</div>
          )}
          <div className="flex flex-wrap gap-3">
            <Button onClick={copyToClipboard} className="flex items-center gap-2">
              {copied ? <Check className="w-4 h-4" /> : <Copy className="w-4 h-4" />} {copied ? "Copied" : "Copy note"}
            </Button>
            <Button variant="ghost" onClick={resetAll} className="flex items-center gap-2">
              <RotateCcw className="w-4 h-4" /> Reset
            </Button>
          </div>
        </CardContent>
      </Card>

      <div className="text-xs text-muted-foreground">
        Includes full list of anesthetics with epi concentrations: Lidocaine 2% (1:100,000), Articaine 4% (1:100,000), Mepivacaine 3% plain / 2% (1:20,000 levonordefrin), Prilocaine 4% plain / (1:200,000 epi), Bupivacaine 0.5% (1:200,000 epi).
      </div>
    </div>
  );
}
