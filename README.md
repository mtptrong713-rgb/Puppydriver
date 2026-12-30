# Puppydriver - Công cụ học luật Việt Nam
Kho lưu trữ tổng hợp phương pháp học tập, biểu mẫu thực tập và công cụ hỗ trợ sinh viên ngành Luật tại Việt Nam.
import re
from pypdf import PdfReader


def clean_text(text: str) -> str:
  # Xóa số trang đứng lẻ ở đầu/cuối dòng và chuẩn hóa khoảng trắng
  text = re.sub(r"^\s*\d+\s*$", "", text, flags=re.MULTILINE)
  text = re.sub(r"\n{3,}", "\n\n", text)
  return text.strip()


def convert_legal_pdf_to_md(pdf_path: str, output_md_path: str, title: str):
  reader = PdfReader(pdf_path)
  md_lines = [f"# {title}\n\n"]

  for i, page in enumerate(reader.pages):
    raw_text = page.extract_text()
    if not raw_text:
      continue

    text = clean_text(raw_text)
    for line in text.split("\n"):
      line = line.strip()
      if not line:
        continue

      # Tự động tạo Heading 2 cho Chương / Phần
      if re.match(r"^(Chương|CHƯƠNG|Phần|PHẦN)\s+[IVXLCDM\d]+", line):
        md_lines.append(f"\n## {line}\n")
      # Tự động tạo Heading 3 cho Điều luật
      elif re.match(r"^Điều\s+\d+\.", line):
        md_lines.append(f"\n### {line}\n")
      # In đậm các khoản (1., 2., ...) hoặc điểm (a), b), ...)
      elif re.match(r"^(\d+\.|[a-zđ]\))\s+", line):
        md_lines.append(f"\n{line}")
      else:
        # Nối dòng bị ngắt do lề PDF
        if md_lines and not md_lines[-1].endswith("\n"):
          md_lines[-1] += f" {line}"
        else:
          md_lines.append(line)

  with open(output_md_path, "w", encoding="utf-8") as f:
    f.write("\n".join(md_lines))
  print(f"Đã xuất thành công: {output_md_path}")


if __name__ == "__main__":
  convert_legal_pdf_to_md(
      "(5) Công ước Hà Nội.pdf",
      "cong-uoc-ha-noi.md",
      "CÔNG ƯỚC CỦA LIÊN HỢP QUỐC VỀ CHỐNG TỘI PHẠM MẠNG (CÔNG ƯỚC HÀ NỘI)",
  )
  convert_legal_pdf_to_md(
      "Bộ-luật-36-2026-QH16.pdf",
      "bo-luat-hinh-su-36-2026.md",
      "BỘ LUẬT HÌNH SỰ (Luật số: 36/2026/QH16)",
  )
