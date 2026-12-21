---
title: paperless-mcp
kind: MCP server
summary: Gives AI assistants such as Claude Code access to a Paperless-ngx document archive, to search, read, upload and organize documents, with guardrails against prompt injection.
repo: gabriel-detassigny/paperless-mcp
tags: [Python, MCP, LLM, Docker, Pydantic]
order: 3
featured: true
---

## The problem

I keep my invoices, receipts and letters in a self-hosted [Paperless-ngx](https://docs.paperless-ngx.com/) archive. Questions like "how much VAT did I pay on hosting last quarter?" mean searching it by hand. Filing new invoices from my mailbox means downloading each attachment, uploading it and tagging it.

An AI assistant can do both, but it has no access to the archive. The [Model Context Protocol](https://modelcontextprotocol.io) (MCP) is the standard way to give it that access.

## The approach

paperless-mcp is an MCP server written in Python with the official MCP SDK. It exposes eleven tools, for searching, reading OCR text, uploading, editing metadata and managing tags, correspondents and document types. It also exposes one resource: an overview of every label that the user can attach as context.

- **Designed for the model's context window:** search results are compact summaries with a short snippet, not full documents. Long OCR text is read in windows. Labels come with their names, so the model doesn't need extra lookup calls.
- **An end-to-end workflow:** paired with an email MCP server, Claude Code finds invoices in a mailbox, saves the attachments, uploads them with the right tags and correspondent, and follows Paperless's background processing until the new documents are ready.
- **Two transports:** stdio for a local assistant, or Streamable HTTP behind bearer-token authentication. The HTTP server is stateless, so it runs behind any reverse proxy and scales to several replicas. A Docker image runs it as a non-root user.

## Security

The model chooses tool arguments after reading text an attacker may control, such as an email body or a document's OCR content. So the server treats every argument as untrusted:

- **Uploads:** only absolute paths inside an allowed directory, once symlinks and `..` are resolved. Files are identified by their content signature, not their extension, so a private key renamed `invoice.pdf` is refused.
- **Edits:** limited to metadata. Tags are added or removed, never replaced, so a partial list can't wipe the rest. Each edit returns the previous values so it can be undone, and is marked as destructive so the assistant can ask for confirmation.
- **Labels:** deleted only when no document uses them. Duplicate names are refused, ignoring case.
- **HTTP:** the server refuses to listen beyond localhost without a token, which is compared in constant time and never logged. Host headers can be restricted.

## Engineering

The code keeps the MCP layer separate from the Paperless API client, so the business logic is tested without a transport. It has over 120 pytest tests with mocked HTTP, strict mypy and Ruff. GitHub Actions runs them on Python 3.12 and 3.13, and checks that the Docker image refuses to start without a token and answers its health check.
