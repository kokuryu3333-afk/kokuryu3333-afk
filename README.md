# Ryuki Arai · NEXDOOR Works

**Founder & Independent Researcher**

I build infrastructure and study what happens when AI agents share work, remember it, and act on it. Based in Japan.

**Research notes · 2026-12-22** | [MAGI](https://github.com/kokuryu3333-afk/MAGI) · [NCDB](https://github.com/kokuryu3333-afk/NCDB) · [Hybrid-Hippocampus](https://github.com/kokuryu3333-afk/Hybrid-Hippocampus) · [Semantic Fortress](https://github.com/kokuryu3333-afk/Semantic-Fortress)

**Running in public** | [Mainichi IT Radio](https://kokuryu3333-afk.github.io/mainichi-it-radio/) — a daily AI-narrated tech radio programme, researched, scripted and published every day ([repository](https://github.com/kokuryu3333-afk/mainichi-it-radio)).

## MAGI

**Who verified the result when a team resumes a task?** A proposal, an execution record and a verification can come from three different agents. The task ID ties the records together. Each record needs its own author.

In a V1 handoff test, one result body and one receipt returned to the workspace. Checks covered duplicate delivery and premature completion. In a separate V2 integration test, the model answered **4 of 4 checks** correctly across two turns through the ASGI entry point, Outbox and authenticated NCDB API. This small run establishes that the components worked together for that scenario. It gives no estimate of long-run accuracy.

## NCDB

**Can B learn from A without claiming A’s experience?** The design keeps the source episode under A and gives B an owner-approved reference. A later verification by B becomes a separate event.

~~~mermaid
flowchart TD
  A[Agent A records an observation] --> O{Owner approves sharing?}
  O -->|Yes| R[Agent B receives a reference]
  O -->|No| D[No shared reference]
  R --> V[Agent B runs a separate check]
  V --> E[Record B as verifier and retain A as source]
~~~

### A synthetic example in Python 3

Copy this into a Python interpreter. The same evidence reaches B twice. The expected result is one reference, with A still credited for the observation. This illustrates the data model only. It does not implement authentication or a production permission check.

~~~python
source = {"id": "demo-01", "observer": "A", "value": 12}
references = set()

def share(episode, reader, approved):
    if approved:
        references.add((reader, episode["id"]))

share(source, "B", False)
assert not references
for _ in range(2):
    share(source, "B", True)
assert references == {("B", "demo-01")}
check = {"source": source["id"], "verifier": "B", "measured": 12}
assert check["measured"] == source["value"]
print(source["observer"], check["verifier"], len(references))  # A B 1
~~~

## Hybrid-Hippocampus

**Research question.** How much context does a returning agent need to recover both the decision and its provenance? A proposed comparison uses the same synthetic conversations with three inputs — full history, summary alone, and summary plus selected source episodes. Score answer correctness and source attribution separately. A correct answer credited to the wrong agent should fail the attribution check. No comparative scores are reported here.

## Semantic Fortress

**Can an approved database change be confined to one row?** In a Windows Server 2025 and SQLite lab, DB Update Sentinel denied a direct update by a standard user. The approved path changed one row and produced an audit record.

| Lab observation | Before | After |
| --- | ---: | ---: |
| Approved target | 10 | 12 |
| Control row | 20 | 20 |

The audit decision was **ALLOW** with one row updated. Configuration substitution checks passed **20/20** and regression checks passed **100/100**. These are internal lab results limited to the tested configurations. They do not establish certification or coverage of other database engines.

## 日本語での概要

MAGIでは、作業を再開したときに提案者・実行者・検証者を区別できるかを研究しています。NCDBでは、別のエージェントの経験を参照しても、誰が最初に観測したのかを残す設計を検討しています。

Hybrid-Hippocampusの次の検証課題は、要約に元の記録を選んで補うと、回答の正しさと出典の正しさがそれぞれどう変わるかです。Semantic Fortress（意味守）では、承認された更新だけを対象行に反映し、監査記録と実際の変更が一致することを試験環境で確認しました。

事業としてはNEXDOOR Worksとして、AIとクラウドの活用診断、レガシーシステム改善の伴走支援を行っています。毎日ITラジオは、その日常運用の一部として毎日公開しています。

*Public research summary. Examples use synthetic data. Production code, private conversations and raw logs are excluded.*
