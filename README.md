# Bot import discord
from discord.ext import commands
from discord import app_commands
import datetime
import json
import os
import sys

sys.path.insert(0, os.path.dirname(os.path.dirname(__file__)))
import config

DATA_FILE = os.path.join(os.path.dirname(os.path.dirname(__file__)), "data", "tickets.json")

CATEGORIES = {
    "messages":   "📝 Message edits, deletes & bulk deletes",
    "members":    "👤 Member join, leave, nick & role changes",
    "moderation": "🔨 Bans & unbans",
    "channels":   "📢 Channel create, delete & updates",
    "roles":      "🏷️ Role create, delete & updates",
    "voice":      "🎙️ Voice channel state changes",
    "server":     "🏠 Server setting changes",
}

COLORS = {
    "join":       0x57F287,
    "leave":      0xED4245,
    "ban":        0xED4245,
    "unban":      0x57F287,
    
