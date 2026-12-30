# Course Report Generator

Fills a university course-report form from the documents a quality-assurance office collects for one
course: the course specification, the grade statistics sheet and the student survey export. The output
is the filled Word form, ready for the department council.

The project was built in 2025 for the Quality Assurance Center's course-report workflow at Pharos
University in Alexandria (Form no. 16); the test used the Pharmacology I (PLC 301) documents for the
Fall 2024-2025 semester.

## Team

Built for the university's quality-assurance office by:

- Moustafa Zaalouk
- Filopater Hany
- Mohammed Hossam
- Mohamed Kamal
- Marwan Gamal

## How it works

1. **Load.** LangChain loaders read the source files (`.pdf`, `.docx`, `.xlsx`, `.csv`) and split them
   into 1000-character chunks with 200 characters of overlap.
2. **Index.** The chunks are embedded with `nomic-embed-text` and stored in a FAISS index.
3. **Retrieve.** The four chunks closest to "Extract detailed course report data" are pulled out.
4. **Extract.** `llama3.2` is asked for one JSON object holding every field of the form.
   `example_report_schema.json` carries the field list and the value format the model has to follow
   (`✔` / `✖` for availability, "96.6% said ..." for survey items, `---` for anything missing).
5. **Fill.** `fill_template()` walks the paragraphs and table cells of `course_report_template.docx`,
   replaces each `{{Field}}` placeholder with its value and saves the report.

Both models run locally through [Ollama](https://ollama.com), so no course document leaves the machine
and no API key is needed.

## What it produced

The run saved in the notebook processed the three PLC 301 files (specification, statistics sheet,
survey export), built the vector index, parsed a complete JSON object and wrote a filled report from
the template.

Treat the numbers as a draft. In that run the statistics section came out as 104 students enrolled,
103 passed and 99.04% pass, which are the figures from the example JSON in the prompt, while the grade
sheet in the same folder totals 257 students with 28 failing. Retrieval over four chunks also means
the model sees only part of each document. A person still has to check every figure against the source
sheet before the report is submitted.

## How to run

```bash
# 1. local model server
ollama pull llama3.2
ollama pull nomic-embed-text

# 2. python packages
pip install -r requirements.txt

# 3. run the notebook
jupyter notebook course_report_generator.ipynb
```

The demo cells write `course_report.docx`. To use it on a real course, point the `files` list at that
course's specification, statistics sheet and survey export. If the form's fields change, edit
`example_report_schema.json`; the prompt and the template both read their field names from it.

`UnstructuredExcelLoader` needs the `unstructured[xlsx]` extra, which is in `requirements.txt`.

## Repository contents

```
course_report_generator.ipynb   the pipeline: loaders, retrieval, extraction prompt, template filling
example_report_schema.json      the form's field list, with example values the model copies the shape of
course_report_template.docx     the blank form, fields marked as {{Field}}
sample_course_spec.docx         synthetic course specification for a demo run
sample_grades.csv               synthetic grade sheet, 60 invented students
sample_report_output.docx       the template filled with the synthetic values, no model call
requirements.txt
```

`sample_report_output.docx` was produced by running `fill_template()` on the template with
`example_report_schema.json`, so it shows the output shape without needing a model.

## Limitations

- The extraction is one retrieval pass over four chunks. A large specification or a long survey export
  is only partly in the model's context, and anything outside those four chunks is invisible to it.
- When the retrieved context does not state a value, the model tends to copy the example value instead
  of returning `---`. The statistics figures above are an instance of that, and it is the reason the
  output needs checking by hand.
- The template filling is plain string replacement: it clears the other runs in a paragraph, so mixed
  formatting inside a cell is lost.
- The pipeline is built around one form (Form no. 16). Another form means a new template, a new schema
  and possibly a different prompt.

## Data

Every file in this repository is synthetic or blank. The student IDs in `sample_grades.csv` are invented
and the staff names are placeholders. No real student records are included.

## AI assistance

This code, its prompt and this README were written with AI assistance working under human direction.
The project owner reviews it before anything is published, and no claim here is offered as
human-authored analysis.
