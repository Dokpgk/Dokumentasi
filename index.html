import type { DocumentItem } from '../types';

/**
 * Normalizes various date/month formats from local input or Google Sheets into YYYY-MM.
 */
export function normalizeMonthString(raw: unknown): string {
  if (raw === undefined || raw === null) return '';
  const str = String(raw).trim();
  if (!str) return '';

  // Date-only YYYY-MM or YYYY-MM-DD (no time/timezone suffix)
  const dateOnlyMatch = str.match(/^(\d{4})-(\d{1,2})(?:-\d{1,2})?$/);
  if (dateOnlyMatch) {
    const year = dateOnlyMatch[1];
    const monthNum = Number(dateOnlyMatch[2]);
    if (monthNum >= 1 && monthNum <= 12) {
      return `${year}-${String(monthNum).padStart(2, '0')}`;
    }
  }

  // ISO timestamp with timezone (e.g. 2026-11-30T17:00:00.000Z in WIB is Dec 2026)
  if (/^\d{4}-\d{2}-\d{2}T/.test(str)) {
    const parsedIso = new Date(str);
    if (!Number.isNaN(parsedIso.getTime())) {
      const year = parsedIso.getFullYear();
      const month = String(parsedIso.getMonth() + 1).padStart(2, '0');
      return `${year}-${month}`;
    }
  }

  // DD/MM/YYYY or D/M/YYYY
  const dmyMatch = str.match(/^(\d{1,2})\/(\d{1,2})\/(\d{4})$/);
  if (dmyMatch) {
    const month = dmyMatch[2].padStart(2, '0');
    const monthNum = Number(month);
    if (monthNum >= 1 && monthNum <= 12) {
      return `${dmyMatch[3]}-${month}`;
    }
  }

  // MM/YYYY
  const myMatch = str.match(/^(\d{1,2})\/(\d{4})$/);
  if (myMatch) {
    const month = myMatch[1].padStart(2, '0');
    const monthNum = Number(month);
    if (monthNum >= 1 && monthNum <= 12) {
      return `${myMatch[2]}-${month}`;
    }
  }

  // Fallback: Date parser for Google Sheets Date strings (e.g. "Tue Dec 01 2026 ...")
  const parsed = new Date(str);
  if (!Number.isNaN(parsed.getTime())) {
    const year = parsed.getFullYear();
    const month = String(parsed.getMonth() + 1).padStart(2, '0');
    return `${year}-${month}`;
  }

  return str;
}

export function getCurrentMonthValue(): string {
  const now = new Date();
  return `${now.getFullYear()}-${String(now.getMonth() + 1).padStart(2, '0')}`;
}

export function formatDateIndo(dateStr: string): string {
  if (!dateStr) return '-';
  const normalized = normalizeMonthString(dateStr);

  if (/^\d{4}-\d{2}$/.test(normalized)) {
    const parsed = new Date(`${normalized}-01T00:00:00`);
    if (!Number.isNaN(parsed.getTime())) {
      return parsed.toLocaleDateString('id-ID', {
        month: 'long',
        year: 'numeric',
      });
    }
  }

  const parsed = new Date(dateStr);
  if (!Number.isNaN(parsed.getTime())) {
    return parsed.toLocaleDateString('id-ID', {
      day: 'numeric',
      month: 'short',
      year: 'numeric',
    });
  }

  return dateStr;
}

const UPLOADED_RASTER_DATA_URL_RE =
  /^data:image\/(?:jpeg|jpg|png|webp|gif|bmp|avif|heic|heif);base64,[a-z0-9+/=]+$/i;

function isGoogleHostedImageUrl(url: string): boolean {
  try {
    const parsed = new URL(url);
    if (parsed.protocol !== 'https:' && parsed.protocol !== 'http:') return false;
    const host = parsed.hostname.toLowerCase();
    if (host === 'drive.google.com') {
      return (
        /\/file\/d\/[a-zA-Z0-9_-]+/.test(parsed.pathname) ||
        (['/open', '/uc', '/thumbnail'].includes(parsed.pathname) &&
          Boolean(parsed.searchParams.get('id')))
      );
    }
    return host === 'googleusercontent.com' || host.endsWith('.googleusercontent.com');
  } catch {
    return false;
  }
}

/**
 * Checks whether a URL represents a real photo uploaded through the app
 * (local raster upload data/blob URL or Google Drive uploaded image URL).
 */
export function isUploadedPhotoUrl(rawUrl: string): boolean {
  if (typeof rawUrl !== 'string') return false;
  const trimmed = rawUrl.trim();
  if (!trimmed) return false;
  const lower = trimmed.toLowerCase();

  if (lower.startsWith('data:')) {
    return UPLOADED_RASTER_DATA_URL_RE.test(trimmed.replace(/\s+/g, ''));
  }

  if (lower.startsWith('blob:')) {
    return trimmed.length > 5;
  }

  return isGoogleHostedImageUrl(trimmed);
}

/**
 * Converts common Google Drive viewer/share links into direct embeddable image URLs
 * and discards non-upload URLs (placeholders, SVGs, arbitrary external links).
 */
export function normalizePhotoUrl(rawUrl: string): string {
  const url = rawUrl.trim();
  if (!url) return '';

  const lower = url.toLowerCase();

  // Keep valid uploaded raster data URLs and blob URLs untouched
  if (lower.startsWith('data:')) {
    return UPLOADED_RASTER_DATA_URL_RE.test(url.replace(/\s+/g, '')) ? url : '';
  }
  if (lower.startsWith('blob:')) {
    return url.length > 5 ? url : '';
  }

  if (!isGoogleHostedImageUrl(url)) {
    return '';
  }

  // Match https://drive.google.com/file/d/<ID>/view...
  const fileMatch = url.match(/drive\.google\.com\/file\/d\/([a-zA-Z0-9_-]+)/);
  if (fileMatch?.[1]) {
    return `https://drive.google.com/thumbnail?id=${fileMatch[1]}&sz=w1200`;
  }

  // Match https://drive.google.com/open?id=<ID> or uc?id=<ID> or uc?export=view&id=<ID>
  const queryMatch = url.match(/drive\.google\.com\/(?:open|uc|thumbnail)\?(?:[^#]*&)?id=([a-zA-Z0-9_-]+)/);
  if (queryMatch?.[1]) {
    return `https://drive.google.com/thumbnail?id=${queryMatch[1]}&sz=w1200`;
  }

  // Keep direct Google Drive CDN (googleusercontent.com) URLs
  return url;
}

export function isValidScriptUrl(url: string): boolean {
  const trimmed = url.trim();
  if (!trimmed) return false;
  try {
    const parsed = new URL(trimmed);
    return parsed.protocol === 'https:';
  } catch {
    return false;
  }
}

export function getScriptUrlValidationError(url: string): string | null {
  const trimmed = url.trim();
  if (!trimmed) return null;
  if (!isValidScriptUrl(trimmed)) {
    return 'Masukkan URL Web App yang valid diawali https://';
  }
  if (trimmed.includes('docs.google.com/spreadsheets')) {
    return 'Ini link Google Spreadsheet, bukan URL Web App. Gunakan URL hasil Deploy Apps Script yang berakhiran /exec.';
  }
  if (trimmed.includes('script.google.com') && trimmed.includes('/edit')) {
    return 'Ini link editor Apps Script (/edit). Klik Deploy → Web App lalu salin URL yang berakhiran /exec.';
  }
  return null;
}

export function normalizeDocRecord(raw: unknown, idx = 0): DocumentItem {
  const item = raw && typeof raw === 'object' ? (raw as Record<string, unknown>) : {};
  const photoRaw = item.photo !== undefined && item.photo !== null ? String(item.photo) : '';
  const photo = normalizePhotoUrl(photoRaw);
  const category = String(item.category || 'Safety Talk').trim() || 'Safety Talk';
  const normalizedDate = normalizeMonthString(item.date);

  return {
    id: String(item.id || `doc-remote-${Date.now()}-${idx}`),
    category,
    title: String(item.title || `Dokumentasi ${category}`).trim(),
    date: normalizedDate,
    location: String(item.location || '-').trim() || '-',
    reporter: String(item.reporter || '-').trim() || '-',
    status: String(item.status || 'Selesai').trim() || 'Selesai',
    description: String(item.description || '').trim(),
    photo,
  };
}

export function hasDisplayablePhoto(doc: DocumentItem | null | undefined): boolean {
  if (!doc || typeof doc !== 'object') return false;
  if (typeof doc.id === 'string' && doc.id.trim().toLowerCase().startsWith('sample-')) {
    return false;
  }
  return isUploadedPhotoUrl(doc.photo);
}

export function formatFileSize(bytes: number): string {
  if (!bytes || bytes <= 0) return '0 KB';
  if (bytes < 1024 * 1024) return `${Math.round(bytes / 1024)} KB`;
  return `${(bytes / (1024 * 1024)).toFixed(2)} MB`;
}

export function estimateDataUrlBytes(dataUrl: string): number {
  if (!dataUrl || !dataUrl.includes(',')) return 0;
  const base64Length = dataUrl.split(',')[1]?.length ?? 0;
  return Math.round((base64Length * 3) / 4);
}

export function compressImageFile(
  file: File,
  maxDim = 1280,
  initialQuality = 0.78
): Promise<{ dataUrl: string; originalSize: number; compressedSize: number } | null> {
  return new Promise((resolve) => {
    if (!file.type.startsWith('image/')) {
      resolve(null);
      return;
    }

    const reader = new FileReader();
    reader.onload = (e) => {
      const rawDataUrl = typeof e.target?.result === 'string' ? e.target.result : '';
      if (!rawDataUrl) {
        resolve(null);
        return;
      }

      const img = new Image();
      img.onload = () => {
        const canvas = document.createElement('canvas');
        const ctx = canvas.getContext('2d');
        if (!ctx) {
          resolve({
            dataUrl: rawDataUrl,
            originalSize: file.size || 0,
            compressedSize: estimateDataUrlBytes(rawDataUrl),
          });
          return;
        }

        const width = img.naturalWidth || img.width;
        const height = img.naturalHeight || img.height;
        let currentMaxDim = maxDim;
        let currentQuality = initialQuality;
        let dataUrl = rawDataUrl;

        for (let attempt = 0; attempt < 8; attempt++) {
          const longest = Math.max(width, height);
          const scale = longest > currentMaxDim ? currentMaxDim / longest : 1;
          canvas.width = Math.max(1, Math.round(width * scale));
          canvas.height = Math.max(1, Math.round(height * scale));
          ctx.fillStyle = '#ffffff';
          ctx.fillRect(0, 0, canvas.width, canvas.height);
          ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
          dataUrl = canvas.toDataURL('image/jpeg', currentQuality);

          if (estimateDataUrlBytes(dataUrl) <= 420 * 1024) {
            break;
          }
          if (currentQuality > 0.45) {
            currentQuality -= 0.1;
          } else {
            currentMaxDim = Math.max(480, Math.round(currentMaxDim * 0.8));
          }
        }

        resolve({
          dataUrl,
          originalSize: file.size || 0,
          compressedSize: estimateDataUrlBytes(dataUrl),
        });
      };
      img.onerror = () =>
        resolve({
          dataUrl: rawDataUrl,
          originalSize: file.size || 0,
          compressedSize: estimateDataUrlBytes(rawDataUrl),
        });
      img.src = rawDataUrl;
    };
    reader.onerror = () => resolve(null);
    reader.readAsDataURL(file);
  });
}

export function sanitizeFileName(name: string): string {
  return name.replace(/[^a-zA-Z0-9_-]+/g, '_').replace(/^_+|_+$/g, '') || 'Dokumentasi';
}
