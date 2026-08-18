# RA-Assist Ethics, Governance & Risk Note

## Risk
**Potential Harm:** Potential Harm

**Control:** Control

**Launch blocker:** Launch Blocker?

## Unsupported AI recommendation
**Potential Harm:** Incorrect coding/audit decision

**Control:** Evidence-grounding requirement; source snippets; human approval

**Launch blocker:** Yes if above threshold

## False negative / missed evidence
**Potential Harm:** Under-coding or missed audit issue

**Control:** Recall testing; mandatory review of uncertain cases

**Launch blocker:** Yes for high-risk scenarios

## PHI/privacy exposure
**Potential Harm:** Unauthorized disclosure

**Control:** Minimum-data design, encryption, access controls, audit logs, retention policy

**Launch blocker:** Yes

## Automation bias
**Potential Harm:** Reviewer accepts weak AI output without checking

**Control:** Show evidence first; confidence + rationale; explicit reviewer action

**Launch blocker:** Yes if UX test shows unsafe reliance

## Model drift
**Potential Harm:** Performance changes across document/provider populations

**Control:** Continuous monitoring and periodic validation

**Launch blocker:** Yes before broad scale

## Prompt/model injection or malicious text
**Potential Harm:** AI follows unsafe instructions in source documents

**Control:** Input sanitization, constrained tools, instruction hierarchy, monitoring

**Launch blocker:** Yes
