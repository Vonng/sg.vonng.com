{{- /* 首页的 Markdown 输出（复制为 Markdown / LLM）：标题、简介、正文，然后列出全书目录与两类查询入口。
       全部取自真实分区，只列出已有正式正文的章节；不另存第二份目录。
       英文首页只有导航数据：按 data/landing/home/en.yaml 输出英文目录，链接指向中文正文。 */ -}}
{{- .Page.Store.Set "tdOutputFormat" "markdown" -}}
{{- if eq site.Language.Lang "zh" -}}
# {{ .Title | strings.TrimSpace }}
{{- with .Description | strings.TrimSpace }}

> {{ replace . "\n" "\n> " }}
{{- end }}
{{- with .RawContent | strings.TrimSpace }}

{{ . }}
{{- end }}
{{- with site.GetPage "/book" }}

## [{{ .LinkTitle }}]({{ .Permalink }})
{{- range .Sections.ByWeight }}{{ if .RegularPagesRecursive }}

### [{{ .LinkTitle }}]({{ .Permalink }})

{{ .Description }}
{{- range .Sections.ByWeight }}{{ if .RegularPagesRecursive }}

#### [{{ .LinkTitle }}]({{ .Permalink }})
{{ range .RegularPagesRecursive.ByWeight }}
- [{{ partial "content/markdown-escape.html" .LinkTitle }}]({{ .Permalink }})
{{- end }}
{{- end }}{{ end }}
{{- end }}{{ end }}
{{- end }}
{{- range slice "/docs/routes" "/docs/profiles" }}{{ with site.GetPage . }}

## [{{ .LinkTitle }}]({{ .Permalink }})
{{ range .RegularPages.ByWeight }}
- [{{ partial "content/markdown-escape.html" .LinkTitle }}]({{ .Permalink }}) — {{ .Description }}
{{- end }}
{{- end }}{{ end }}

## 查询与说明
{{ range slice "/docs/glossary" "/docs/about" }}{{ with site.GetPage . }}
- [{{ partial "content/markdown-escape.html" .LinkTitle }}]({{ .Permalink }}) — {{ .Description }}
{{- end }}{{ end }}
{{- else -}}
# {{ .Title | strings.TrimSpace }}
{{- with .Description | strings.TrimSpace }}

> {{ replace . "\n" "\n> " }}
{{- end }}
{{- with .RawContent | strings.TrimSpace }}

{{ . }}
{{- end }}
{{- $home := index (index hugo.Data "landing") "home" | default dict -}}
{{- range (index $home site.Language.Lang | default dict).sections }}
{{- $data := .data -}}
{{- if eq .key "contents" }}

## {{ $data.title }}

{{ $data.desc }}
{{- range $data.items }}{{ $item := . }}{{ with partial "sg/home/page.html" .page }}

### [{{ $item.title | default .LinkTitle }}]({{ .Permalink }})

{{ $item.desc }}
{{ range .Sections.ByWeight }}{{ if .RegularPagesRecursive }}{{ $slug := path.Base (strings.TrimSuffix "/" .RelPermalink) }}{{ $ch := index ($item.chapters | default dict) $slug | default dict }}
- [{{ $ch.title | default .LinkTitle }}]({{ .Permalink }}){{ with $ch.desc }} — {{ . }}{{ end }}
{{- end }}{{ end }}
{{- end }}{{ end }}
{{- else if in (slice "routes" "profiles") .key }}

## {{ $data.title }}

{{ $data.desc }}
{{ range $data.items }}{{ $item := . }}{{ with partial "sg/home/page.html" .page }}
- [{{ $item.name }}]({{ .Permalink }}) — {{ $item.desc }}
{{- end }}{{ end }}
{{- end }}
{{- end }}
{{- end }}
