---
name: arxiv-download
description: 从arXiv批量下载论文PDF。当用户要求下载论文、搜索论文、批量获取学术文章时使用。
---

# arXiv论文下载工具

从arXiv批量下载论文PDF文件到本地。

## 触发条件

- 用户说"下载论文"、"帮我下载XXX论文"
- 用户说"搜索论文并下载"
- 用户要求批量获取学术文章
- 用户提到arXiv

## 命令格式

```
/arxiv-download <关键词> [--years N] [--max N] [--output DIR]
```

## 参数说明

| 参数 | 必需 | 默认值 | 说明 |
|------|------|--------|------|
| `<关键词>` | ✅ | - | 搜索关键词，用英文，如 "database audit" |
| `--years N` | ❌ | 1 | 搜索最近N年的论文 |
| `--max N` | ❌ | 50 | 最大下载数量 |
| `--output DIR` | ❌ | papers/ | 下载保存目录 |

## 使用示例

### 示例1：基础用法
```
/arxiv-download "database audit"
```
下载最近1年的database audit相关论文，最多50篇，保存到 papers/ 目录

### 示例2：指定年份和数量
```
/arxiv-download "SQL injection" --years 5 --max 100
```
下载最近5年的SQL injection相关论文，最多100篇

### 示例3：指定输出目录
```
/arxiv-download "machine learning" --output ./my_papers
```
下载到 ./my_papers 目录

### 自然语言示例

用户也可以直接描述需求：
- "帮我下载最近3年的数据库审计论文"
- "下载LLM安全相关的论文，最多20篇"
- "找一些SQL注入检测的论文保存到security目录"

## 执行流程

```
┌─────────────────────────┐
│ 1. 解析用户请求         │
│    - 提取关键词         │
│    - 解析年份/数量参数  │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│ 2. 调用arXiv API搜索    │
│    - 按日期排序         │
│    - 筛选年份范围       │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│ 3. 显示论文列表         │
│    - ID、标题、日期     │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│ 4. 批量下载PDF          │
│    - 跳过已存在文件     │
│    - 显示下载进度       │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│ 5. 输出下载结果         │
│    - 成功/跳过/失败数量 │
│    - 文件保存位置       │
└─────────────────────────┘
```

## 执行脚本

```python
import os
import sys
import time
import argparse
from datetime import datetime, timedelta, timezone
from pathlib import Path

# 检查并安装依赖
def ensure_dependencies():
    try:
        import arxiv
        import requests
    except ImportError:
        print("正在安装依赖...")
        os.system(f"{sys.executable} -m pip install arxiv requests -q")
        import arxiv
        import requests

ensure_dependencies()
import arxiv
import requests


def search_papers(keyword: str, years: int = 1, max_results: int = 50):
    """搜索arXiv论文"""
    print(f"搜索: '{keyword}' (最近{years}年)")

    date_from = datetime.now(timezone.utc) - timedelta(days=years * 365)

    search = arxiv.Search(
        query=keyword,
        max_results=max_results,
        sort_by=arxiv.SortCriterion.SubmittedDate,
        sort_order=arxiv.SortOrder.Descending
    )

    client = arxiv.Client()
    papers = []

    for result in client.results(search):
        published = result.published
        if published < date_from:
            continue

        paper = {
            "id": result.entry_id.split("/")[-1],
            "title": result.title,
            "authors": [a.name for a in result.authors],
            "published": published.strftime("%Y-%m-%d"),
            "abstract": result.summary,
            "pdf_url": result.pdf_url
        }
        papers.append(paper)

    print(f"找到 {len(papers)} 篇论文")
    return papers


def download_papers(papers: list, output_dir: Path):
    """批量下载PDF"""
    output_dir.mkdir(parents=True, exist_ok=True)

    success = 0
    skip = 0
    fail = 0

    for i, paper in enumerate(papers, 1):
        pdf_path = output_dir / f"{paper['id']}.pdf"

        if pdf_path.exists():
            print(f"[{i}/{len(papers)}] {paper['id']} - 已存在，跳过")
            skip += 1
            continue

        print(f"[{i}/{len(papers)}] {paper['id']} - 下载中... {paper['title'][:40]}")

        try:
            pdf_url = f"https://arxiv.org/pdf/{paper['id']}.pdf"
            response = requests.get(pdf_url, timeout=60)
            response.raise_for_status()

            with open(pdf_path, 'wb') as f:
                f.write(response.content)

            success += 1
            time.sleep(0.5)

        except Exception as e:
            print(f"  下载失败: {e}")
            fail += 1

    return success, skip, fail


def main():
    parser = argparse.ArgumentParser(description="arXiv论文下载工具")
    parser.add_argument("keyword", help="搜索关键词")
    parser.add_argument("--years", type=int, default=1, help="搜索最近N年")
    parser.add_argument("--max", type=int, default=50, help="最大下载数量")
    parser.add_argument("--output", type=str, default="papers", help="输出目录")

    args = parser.parse_args()
    output_dir = Path(args.output)

    print("=" * 50)
    print("arXiv 论文下载工具")
    print("=" * 50)

    papers = search_papers(args.keyword, args.years, args.max)

    if not papers:
        print("没有找到论文")
        return

    print()
    print("论文列表:")
    for i, p in enumerate(papers[:10], 1):
        print(f"  {i}. [{p['id']}] {p['published']} - {p['title'][:50]}")
    if len(papers) > 10:
        print(f"  ... 还有 {len(papers) - 10} 篇")

    print()
    print("开始下载...")
    success, skip, fail = download_papers(papers, output_dir)

    print()
    print("=" * 50)
    print(f"下载完成: 成功 {success}, 跳过 {skip}, 失败 {fail}")
    print(f"保存位置: {output_dir.absolute()}")
    print("=" * 50)


if __name__ == "__main__":
    main()
```

## 输出示例

```
==================================================
arXiv 论文下载工具
==================================================
搜索: 'database audit' (最近5年)
找到 16 篇论文

论文列表:
  1. [2603.02963v1] 2026-03-03 - Multi-Agent Honeypot-Based...
  2. [2601.01254v1] 2026-01-03 - Entity-Aware and Secure Query...
  3. [2509.05891v1] 2025-09-07 - MemTraceDB: Reconstructing MySQL...
  ...

开始下载...
[1/16] 2603.02963v1 - 下载中... Multi-Agent Honeypot-Based...
[2/16] 2601.01254v1 - 下载中... Entity-Aware and Secure Query...
...

==================================================
下载完成: 成功 16, 跳过 0, 失败 0
保存位置: /Users/xxx/papers
==================================================
```

## 注意事项

1. **关键词使用英文**：arXiv是英文论文库，英文关键词效果更好
2. **自动跳过已下载**：已存在的PDF文件会自动跳过
3. **支持断点续传**：中断后再次运行会继续下载
4. **网络要求**：需要能访问 arXiv API
5. **请求间隔**：下载间隔0.5秒，避免被封禁
