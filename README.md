import os
import json
import random
import requests
import webbrowser
import sys
import signal
import time
from threading import Timer, Thread
from flask import Flask, render_template, request, jsonify
from concurrent.futures import ThreadPoolExecutor, as_completed

# ── Dynamic Path Adjuster for PyInstaller ────────────────────────────────────
def resource_path(relative_path):
    """ Get absolute path to resource, works for dev and for PyInstaller """
    try:
        base_path = sys._MEIPASS
    except Exception:
        base_path = os.path.abspath(".")
    return os.path.join(base_path, relative_path)

app = Flask(__name__, template_folder=resource_path("templates"))

# ── Setup Configurations ──────────────────────────────────────────────────────
PROFILES_FILE = "profiles.json"
SETTINGS_FILE = "settings.json"
CUSTOM_GAMES_FILE = "custom_games.json"
DEFAULT_SETTINGS = {"max_workers": 10, "api_key": ""}
PORT = 5000

# Global tracking variable for the auto-shutdown heartbeat
LAST_HEARTBEAT_TIME = time.time()

# ── Dynamic File System Layout Bootstrap ──────────────────────────────────────
INDEX_HTML_CONTENT = """<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>🎮 Steam Game Picker</title>
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
    <script defer src="https://cdn.jsdelivr.net/npm/alpinejs@3.x.x/dist/cdn.min.js"></script>
</head>
<body class="bg-slate-950 text-slate-100 font-sans min-h-screen">
    <div x-data="steamApp()" x-init="init()" class="container mx-auto px-4 py-8 max-w-6xl">
        
        <div x-show="!apiKey" class="mb-6 bg-red-950/40 border border-red-900/60 p-4 rounded-xl flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4">
            <div>
                <h4 class="text-sm font-bold text-red-400">⚠️ Missing Steam API Key</h4>
                <p class="text-xs text-slate-400 mt-0.5">You need a Steam Web API key to query official game libraries. (Manual bulk items will still work without one!)</p>
            </div>
            <button @click="activeTab = 'settings'" class="bg-red-900/60 hover:bg-red-800/60 text-red-200 text-xs font-bold px-3 py-1.5 rounded-lg transition shrink-0">
                Fix in Settings
            </button>
        </div>

        <header class="text-center mb-12 border-b border-slate-800 pb-6">
            <h1 class="text-4xl font-extrabold tracking-wider text-transparent bg-clip-text bg-gradient-to-r from-blue-400 via-indigo-400 to-purple-500">
                🎮 STEAM GAME PICKER
            </h1>
            <p class="text-slate-400 mt-2">Can't decide what to play? Let fate choose.</p>
        </header>

        <div class="grid grid-cols-1 lg:grid-cols-4 gap-8">
            <div class="lg:col-span-1 space-y-4">
                <div class="flex bg-slate-900 p-1 rounded-xl border border-slate-800 text-[11px] font-bold">
                    <button @click="activeTab = 'tools'" :class="activeTab === 'tools' ? 'bg-indigo-600 text-white' : 'text-slate-400 hover:text-slate-200'" class="flex-1 py-2 rounded-lg transition">
                        🎲 Tools
                    </button>
                    <button @click="activeTab = 'profiles'" :class="activeTab === 'profiles' ? 'bg-indigo-600 text-white' : 'text-slate-400 hover:text-slate-200'" class="flex-1 py-2 rounded-lg transition flex items-center justify-center gap-1">
                        ⚙️ Library 
                        <span x-show="selectedProfiles.length > 0" class="bg-slate-950 text-indigo-400 px-1.5 py-0.5 rounded-full text-[10px]" x-text="selectedProfiles.length"></span>
                    </button>
                    <button @click="activeTab = 'settings'" :class="activeTab === 'settings' ? 'bg-indigo-600 text-white' : 'text-slate-400 hover:text-slate-200'" class="flex-1 py-2 rounded-lg transition">
                        ⚙️ Setup
                    </button>
                </div>

                <div x-show="activeTab === 'tools'" class="bg-slate-900 border border-slate-800 p-5 rounded-2xl shadow-xl space-y-4">
                    <h2 class="text-lg font-bold text-indigo-400 border-b border-slate-800 pb-2">🎲 Decision Tools</h2>
                    <div x-show="games.length > 0" class="space-y-3">
                        <button @click="pickRandom()" class="w-full bg-gradient-to-r from-blue-600 to-indigo-600 hover:from-blue-500 hover:to-indigo-500 font-bold text-sm py-2.5 px-4 rounded-xl shadow transition">
                            Pick a Random Game
                        </button>
                        <button @click="pickRandomUnplayed()" class="w-full bg-slate-800 hover:bg-slate-700 text-slate-200 font-semibold text-sm py-2 px-4 rounded-xl transition">
                            Pick Unplayed Game (For Me)
                        </button>
                        <button @click="fetchRatings()" :disabled="loadingRatings || !apiKey" class="w-full border border-slate-700 hover:bg-slate-800 text-slate-300 font-medium text-xs py-2 px-4 rounded-xl transition disabled:opacity-50">
                            <span x-text="loadingRatings ? 'Loading Scores...' : '🔥 Load Community Ratings'"></span>
                        </button>
                    </div>
                    <div x-show="games.length === 0" class="text-center py-6 text-slate-500 text-xs italic">
                        No active games found. Add some profiles or register manual games!
                    </div>
                </div>

                <div x-show="activeTab === 'profiles'" class="space-y-4">
                    <div class="bg-slate-900 border border-slate-800 p-5 rounded-2xl shadow-xl space-y-4">
                        <div class="flex justify-between items-center border-b border-slate-800 pb-2">
                            <h2 class="text-base font-bold text-indigo-400">⚙️ Active Profiles</h2>
                            <div class="flex gap-2">
                                <button @click="selectAllProfiles()" class="text-[10px] text-slate-400 hover:text-white uppercase font-bold tracking-wide">All</button>
                                <span class="text-slate-700">|</span>
                                <button @click="clearAllProfiles()" class="text-[10px] text-slate-400 hover:text-white uppercase font-bold tracking-wide">None</button>
                            </div>
                        </div>
                        <p class="text-[10px] text-amber-400 font-semibold italic bg-amber-950/30 border border-amber-900/40 p-2 rounded-lg">
                            💡 First profile is "Me".
                        </p>
                        <div class="space-y-2 max-h-48 overflow-y-auto pr-1">
                            <template x-for="(profile, index) in profileList" :key="profile.name">
                                <div class="flex items-center justify-between bg-slate-950/50 p-2 rounded-lg border border-slate-800/60 hover:border-slate-700/60 transition gap-1">
                                    <label class="flex items-center gap-2 cursor-pointer flex-1 py-0.5 truncate">
                                        <input type="checkbox" :value="profile.name" x-model="selectedProfiles" @change="loadGames()" class="rounded border-slate-700 text-indigo-600 bg-slate-950 focus:ring-0">
                                        <span class="font-medium text-sm text-slate-200 truncate">
                                            <span x-text="profile.name"></span>
                                            <span x-show="index === 0" class="text-[10px] text-indigo-400 ml-1 font-bold bg-indigo-950 px-1 py-0.5 rounded">Me</span>
                                        </span>
                                    </label>
                                    <div class="flex items-center bg-slate-900 px-1 py-0.5 rounded border border-slate-800 shrink-0">
                                        <button @click="moveProfile(profile.name, 'up')" :disabled="index === 0" class="text-slate-500 hover:text-indigo-400 disabled:opacity-20 px-1 text-xs font-bold transition">▲</button>
                                        <button @click="moveProfile(profile.name, 'down')" :disabled="index === profileList.length - 1" class="text-slate-500 hover:text-indigo-400 disabled:opacity-20 px-1 text-xs font-bold transition">▼</button>
                                    </div>
                                    <button @click="deleteProfile(profile.name)" class="text-slate-500 hover:text-red-400 text-xs px-1.5 py-1 transition shrink-0">✕</button>
                                </div>
                            </template>
                            <p x-show="profileList.length === 0" class="text-xs text-slate-500 italic text-center py-2">No profiles added yet.</p>
                        </div>
                        
                        <div class="border-t border-slate-800 pt-4 space-y-2">
                            <div class="flex items-center justify-between">
                                <span class="text-[11px] font-bold text-slate-400 tracking-wider block uppercase">Add New Account</span>
                                <a href="https://steamid.io/" target="_blank" class="text-[10px] text-indigo-400 hover:text-indigo-300 font-semibold flex items-center gap-0.5 transition">
                                    Find your Steam ID ↗
                                </a>
                            </div>
                            <input type="text" x-model="newProfile.name" placeholder="Profile Name (e.g., John)" class="w-full bg-slate-950 text-sm border border-slate-800 rounded-lg px-3 py-1.5 focus:outline-none focus:border-indigo-500">
                            <input type="text" x-model="newProfile.sid" placeholder="17-Digit Steam ID" class="w-full bg-slate-950 text-sm border border-slate-800 rounded-lg px-3 py-1.5 focus:outline-none focus:border-indigo-500">
                            <button @click="addProfile()" class="w-full text-xs font-bold bg-indigo-600 hover:bg-indigo-500 text-white rounded-lg py-2 transition">＋ Register Profile</button>
                        </div>
                    </div>

                    <div class="bg-slate-900 border border-slate-800 p-5 rounded-2xl shadow-xl space-y-4">
                        <h2 class="text-base font-bold text-indigo-400 border-b border-slate-800 pb-2">📋 Bulk Add Games</h2>
                        <div class="space-y-2 text-xs">
                            <div>
                                <label class="text-[10px] uppercase tracking-wide font-semibold text-slate-400 block mb-1">Game Titles (One per line)</label>
                                <textarea x-model="bulkGamesInput" rows="4" placeholder="Minecraft&#10;Valorant&#10;World of Warcraft" class="w-full bg-slate-950 border border-slate-800 rounded-lg px-3 py-2 text-slate-200 focus:outline-none focus:border-indigo-500 font-mono text-[11px] leading-relaxed resize-none"></textarea>
                                <p class="text-[10px] text-slate-500 mt-1">⚠️ Identical duplicate titles will be automatically ignored.</p>
                            </div>
                            <div>
                                <label class="text-[10px] uppercase tracking-wide font-semibold text-slate-400 block mb-1">Assign Ownership To:</label>
                                <div class="bg-slate-950 p-2 rounded-lg border border-slate-800 max-h-32 overflow-y-auto space-y-1">
                                    <template x-for="p in profileList" :key="p.name">
                                        <label class="flex items-center gap-2 cursor-pointer py-0.5 text-slate-300 hover:text-white">
                                            <input type="checkbox" :value="p.name" x-model="bulkGamesOwners" class="rounded border-slate-700 text-indigo-600 bg-slate-950 focus:ring-0">
                                            <span x-text="p.name"></span>
                                        </label>
                                    </template>
                                    <p x-show="profileList.length === 0" class="text-[11px] text-slate-500 italic">Create profiles above first to assign owners.</p>
                                </div>
                            </div>
                            <button @click="addBulkGames()" class="w-full text-xs font-bold bg-emerald-600 hover:bg-emerald-500 text-white rounded-lg py-2 transition mt-2">
                                🚀 Import Games List
                            </button>
                        </div>
                    </div>
                </div>

                <div x-show="activeTab === 'settings'" class="bg-slate-900 border border-slate-800 p-5 rounded-2xl shadow-xl space-y-4">
                    <h2 class="text-lg font-bold text-indigo-400 border-b border-slate-800 pb-2">⚙️ App Settings</h2>
                    
                    <div class="space-y-2">
                        <label class="text-[11px] font-bold text-slate-400 tracking-wider block uppercase">Steam Web API Key</label>
                        <input type="password" x-model="apiKey" placeholder="Paste your Steam API Key" class="w-full bg-slate-950 text-sm border border-slate-800 rounded-lg px-3 py-2 focus:outline-none focus:border-indigo-500">
                        <p class="text-[10px] text-slate-500 leading-normal">
                            Get yours instantly from the <a href="https://steamcommunity.com/dev/apikey" target="_blank" class="text-indigo-400 hover:underline">Steam Dev Portal</a>.
                        </p>
                        <button @click="saveApiKey()" class="w-full text-xs font-bold bg-emerald-600 hover:bg-emerald-500 text-white rounded-lg py-2 transition">💾 Save API Key</button>
                    </div>

                    <div class="border-t border-slate-800 pt-4">
                        <button @click="shutdownServer()" class="w-full text-xs font-bold bg-red-950/40 hover:bg-red-900/60 text-red-400 border border-red-900/60 rounded-lg py-2 transition tracking-wide">
                            🔌 Shutdown Server
                        </button>
                    </div>
                </div>
            </div>

            <div class="lg:col-span-3 space-y-6">
                <div class="bg-slate-900 border border-slate-800 p-4 rounded-2xl flex flex-col md:flex-row gap-4 items-center justify-between shadow-md">
                    <div class="relative w-full md:w-72 flex items-center gap-2">
                        <div class="relative flex-1">
                            <input type="text" x-model="searchQuery" placeholder="🔍 Search combined library..." class="w-full bg-slate-950 border border-slate-800 rounded-xl px-4 py-2 text-sm focus:outline-none focus:border-indigo-500">
                        </div>
                        <span x-show="!loadingGames" class="bg-indigo-950/80 text-indigo-400 border border-indigo-900/50 text-[11px] font-bold px-2.5 py-2 rounded-xl whitespace-nowrap shrink-0">
                            Total: <span class="text-white" x-text="filteredGames.length"></span> Games
                        </span>
                    </div>
                    <div class="flex gap-4 w-full md:w-auto text-xs font-semibold">
                        <select x-model="filterPlaytime" class="bg-slate-950 border border-slate-800 rounded-xl px-3 py-2 focus:outline-none">
                            <option value="all">All Playtime</option>
                            <option value="unplayed">Unplayed By Me</option>
                            <option value="played">Played By Me</option>
                            <option value="custom">Manually Added Only</option>
                        </select>
                        <select x-model="sortBy" class="bg-slate-950 border border-slate-800 rounded-xl px-3 py-2 focus:outline-none">
                            <option value="name">Sort by Name</option>
                            <option value="playtime">Sort by Playtime (Highest)</option>
                            <option value="ownership">Sort by Most Owned</option>
                            <option value="rating" x-show="hasRatings">Highest Rated</option>
                        </select>
                    </div>
                </div>

                <div x-show="loadingGames" class="text-center py-20">
                    <div class="animate-spin rounded-full h-12 w-12 border-b-2 border-indigo-500 mx-auto mb-4"></div>
                    <p class="text-slate-400 text-sm">Querying active libraries and loading custom entries...</p>
                </div>

                <div x-show="featuredGame" class="bg-gradient-to-r from-indigo-950 to-purple-950 border-2 border-indigo-500/40 p-6 rounded-2xl shadow-2xl relative">
                    <button @click="featuredGame = null" class="absolute top-4 right-4 text-slate-400 hover:text-white font-bold">✕ Dismiss</button>
                    <div class="flex flex-col md:flex-row gap-6 items-center">
                        <img :src="featuredGame?.img_url" class="w-48 h-24 object-cover rounded-xl shadow-lg border border-slate-700/50" @error="$el.src='https://images.unsplash.com/photo-1538481199705-c710c4e965fc?auto=format&fit=crop&w=460&q=80'">
                        <div class="flex-1 text-center md:text-left">
                            <span class="text-xs font-bold uppercase tracking-wider px-2 py-0.5 bg-indigo-500/20 text-indigo-300 rounded-full">✨ Selected Pick</span>
                            <h3 class="text-2xl font-bold mt-1 text-white" x-text="featuredGame?.name"></h3>
                            <div class="mt-2 space-y-1 text-xs text-slate-300">
                                <span class="font-bold text-slate-400 block mb-1">Playtime / Ownership Breakdown:</span>
                                <template x-for="p in featuredGame?._owner_breakdown">
                                    <div class="flex justify-between max-w-xs bg-slate-950/40 px-2 py-1 rounded border border-slate-800/50">
                                        <span class="font-medium" x-text="p.name"></span>
                                        <span class="text-white" x-text="formatPlaytime(p.playtime, featuredGame?._is_custom)"></span>
                                    </div>
                                </template>
                            </div>
                            <div class="mt-4" x-show="!featuredGame?._is_custom">
                                <a :href="featuredGame?.store_url" target="_blank" class="inline-block text-xs font-bold bg-white text-slate-950 px-4 py-2 rounded-lg hover:bg-slate-200 transition">Open Steam Store ↗</a>
                            </div>
                        </div>
                    </div>
                </div>

                <div x-show="!loadingGames" class="grid grid-cols-2 md:grid-cols-3 gap-4">
                    <template x-for="game in filteredGames" :key="game.appid">
                        <div class="bg-slate-900 border border-slate-800/80 rounded-xl overflow-hidden hover:border-slate-700 shadow transition duration-200 group relative">
                            <button x-show="game._is_custom" @click.stop="deleteCustomGame(game.appid)" class="absolute top-2 left-2 z-10 bg-black/70 hover:bg-red-900/90 text-slate-400 hover:text-white p-1 rounded-md text-[10px] font-bold transition">
                                ✕ Delete
                            </button>

                            <div class="relative aspect-video bg-slate-950">
                                <img :src="game.img_url" class="w-full h-full object-cover group-hover:scale-105 transition duration-300" @error="$el.src='https://images.unsplash.com/photo-1538481199705-c710c4e965fc?auto=format&fit=crop&w=460&q=80'">
                                <div x-show="game._unplayed_by_me && !game._is_custom" class="absolute top-2 right-2 bg-emerald-500/90 text-slate-950 font-extrabold text-[10px] px-2 py-0.5 rounded shadow">My Backlog</div>
                                <div x-show="game._is_custom" class="absolute top-2 right-2 bg-blue-500/90 text-slate-950 font-extrabold text-[10px] px-2 py-0.5 rounded shadow">Manual Entry</div>
                            </div>
                            <div class="p-3.5 space-y-2">
                                <h4 class="font-bold text-sm text-slate-200 line-clamp-1 group-hover:text-white" x-text="game.name"></h4>
                                <div class="space-y-1 bg-slate-950/60 p-2 rounded-lg border border-slate-800 text-[11px]">
                                    <template x-for="owner in game._owner_breakdown">
                                        <div class="flex items-center justify-between text-slate-400">
                                            <span class="truncate max-w-24" x-text="owner.name"></span>
                                            <span class="font-semibold text-slate-200" x-text="formatPlaytime(owner.playtime, game._is_custom)"></span>
                                        </div>
                                    </template>
                                </div>
                                <div x-show="game.score_pct !== undefined && !game._is_custom" class="text-[11px] border-t border-slate-800/60 pt-2 flex items-center justify-between">
                                    <span class="font-semibold text-blue-400" x-text="game.score_pct ? game.score_pct + '% Positive' : 'No Reviews'"></span>
                                    <span class="text-slate-500 truncate max-w-28 text-right" x-text="game.review_label"></span>
                                </div>
                            </div>
                        </div>
                    </template>
                </div>

                <div x-show="!loadingGames && filteredGames.length === 0" class="text-center py-20 border border-dashed border-slate-800 rounded-2xl bg-slate-900/20">
                    <p class="text-slate-500 text-sm">No games matching current view parameters found.</p>
                </div>
            </div>
        </div>
    </div>

    <script>
        function steamApp() {
            return {
                activeTab: 'tools',
                profileList: [], selectedProfiles: [], games: [], newProfile: { name: '', sid: '' },
                bulkGamesInput: '', bulkGamesOwners: [],
                searchQuery: '', filterPlaytime: 'all', sortBy: 'name', featuredGame: null,
                loadingGames: false, loadingRatings: false, hasRatings: false, apiKey: '',
                async init() { 
                    await this.loadSettings();
                    await this.loadProfiles(); 
                    this.selectAllProfiles();
                    this.startHeartbeatLoop();
                },
                startHeartbeatLoop() {
                    const sendPing = () => {
                        fetch('/api/heartbeat', { method: 'POST' }).catch(() => {});
                    };
                    sendPing();
                    setInterval(sendPing, 3000);
                },
                async loadSettings() {
                    const res = await fetch('/api/settings');
                    const data = await res.json();
                    this.apiKey = data.api_key || '';
                },
                async saveApiKey() {
                    const res = await fetch('/api/settings', {
                        method: 'POST', headers: {'Content-Type': 'application/json'},
                        body: JSON.stringify({ api_key: this.apiKey })
                    });
                    if(res.ok) {
                        alert("API Key configuration stored locally successfully.");
                        this.loadGames();
                    }
                },
                async loadProfiles() { 
                    const res = await fetch('/api/profiles'); 
                    this.profileList = await res.json(); 
                },
                selectAllProfiles() {
                    this.selectedProfiles = this.profileList.map(p => p.name);
                    this.loadGames();
                },
                clearAllProfiles() {
                    this.selectedProfiles = [];
                    this.loadGames();
                },
                async addProfile() {
                    if(!this.newProfile.name || !this.newProfile.sid) return;
                    const res = await fetch('/api/profiles', {
                        method: 'POST', headers: {'Content-Type': 'application/json'},
                        body: JSON.stringify({ name: this.newProfile.name, steam_id: this.newProfile.sid })
                    });
                    if (res.ok) { 
                        this.profileList = await res.json(); 
                        if (!this.selectedProfiles.includes(this.newProfile.name)) {
                            this.selectedProfiles.push(this.newProfile.name);
                        }
                        this.newProfile = { name: '', sid: '' }; 
                        this.loadGames();
                    }
                },
                async deleteProfile(name) {
                    const res = await fetch(`/api/profiles?name=${encodeURIComponent(name)}`, { method: 'DELETE' });
                    this.profileList = await res.json();
                    this.selectedProfiles = this.selectedProfiles.filter(p => p !== name);
                    this.loadGames();
                },
                async moveProfile(name, direction) {
                    const res = await fetch('/api/profiles/reorder', {
                        method: 'POST', headers: {'Content-Type': 'application/json'},
                        body: JSON.stringify({ name: name, direction: direction })
                    });
                    if (res.ok) {
                        this.profileList = await res.json();
                        this.loadGames();
                    }
                },
                async addBulkGames() {
                    if (!this.bulkGamesInput.trim()) return alert("Please type or paste at least one game title.");
                    if (this.bulkGamesOwners.length === 0) return alert("Please check at least one profile owner to assign ownership.");
                    
                    const res = await fetch('/api/custom-games-bulk', {
                        method: 'POST', headers: {'Content-Type': 'application/json'},
                        body: JSON.stringify({
                            raw_input: this.bulkGamesInput,
                            owners: this.bulkGamesOwners
                        })
                    });
                    if(res.ok) {
                        const report = await res.json();
                        this.bulkGamesInput = '';
                        this.bulkGamesOwners = [];
                        
                        // Show visual breakdown of what was processed
                        alert(`Import Completed!\\n✨ Added: ${report.imported_count} new games.\\n⚠️ Ignored: ${report.ignored_count} duplicate titles.`);
                        this.loadGames();
                    }
                },
                async deleteCustomGame(id) {
                    if(confirm("Remove this manual game entry completely?")) {
                        const res = await fetch(`/api/custom-games?id=${id}`, { method: 'DELETE' });
                        if(res.ok) this.loadGames();
                    }
                },
                async loadGames() {
                    this.featuredGame = null; this.hasRatings = false;
                    if(this.selectedProfiles.length === 0) { this.games = []; return; }
                    this.loadingGames = true;
                    let query = this.selectedProfiles.map(p => `profile=${encodeURIComponent(p)}`).join('&');
                    const res = await fetch(`/api/games?${query}`);
                    this.games = await res.json();
                    this.loadingGames = false;
                },
                async fetchRatings() {
                    if (this.games.length === 0 || !this.apiKey) return;
                    this.loadingRatings = true;
                    const steamGamesOnly = this.games.filter(g => !g._is_custom);
                    const res = await fetch('/api/ratings', {
                        method: 'POST', headers: {'Content-Type': 'application/json'},
                        body: JSON.stringify({ games: steamGamesOnly })
                    });
                    const scores = await res.json();
                    this.games = this.games.map(g => ({ ...g, ...(scores[g.appid] || {}) }));
                    this.hasRatings = true; this.loadingRatings = false;
                },
                async shutdownServer() {
                    if (confirm("Are you sure you want to stop the application server? This browser tab will become inactive.")) {
                        try {
                            await fetch('/api/shutdown', { method: 'POST' });
                        } catch (e) {}
                        document.body.innerHTML = '<div class="text-center py-20 text-slate-400 font-sans"><h1 class="text-2xl font-bold mb-2">🔌 Server Disconnected</h1><p>The application backend process has terminated successfully.</p></div>';
                    }
                },
                pickRandom() {
                    if(this.filteredGames.length === 0) return;
                    this.featuredGame = this.filteredGames[Math.floor(Math.random() * this.filteredGames.length)];
                },
                pickRandomUnplayed() {
                    const unplayed = this.filteredGames.filter(g => g._unplayed_by_me && !g._is_custom);
                    if(unplayed.length === 0) return alert("No unplayed Steam backlog games found inside current configurations.");
                    this.featuredGame = unplayed[Math.floor(Math.random() * unplayed.length)];
                },
                formatPlaytime(minutes, isCustom) {
                    if(isCustom) return "Owned (Manual)";
                    if(!minutes) return "Never played";
                    let h = Math.floor(minutes / 60);
                    let m = minutes % 60;
                    return h === 0 ? `${m}m` : `${h}h ${m}m`;
                },
                get filteredGames() {
                    let list = [...this.games];
                    if(this.searchQuery.trim()) {
                        let q = this.searchQuery.toLowerCase();
                        list = list.filter(g => g.name.toLowerCase().includes(q));
                    }
                    if(this.filterPlaytime === 'unplayed') list = list.filter(g => g._unplayed_by_me && !g._is_custom);
                    if(this.filterPlaytime === 'played') list = list.filter(g => !g._unplayed_by_me && !g._is_custom);
                    if(this.filterPlaytime === 'custom') list = list.filter(g => g._is_custom);
                    
                    if(this.sortBy === 'name') {
                        list.sort((a,b) => a.name.localeCompare(b.name));
                    }
                    if(this.sortBy === 'playtime') {
                        // Aggregate total playtime across all active owners
                        const getTotalPlaytime = (game) => 
                            game._owner_breakdown.reduce((sum, owner) => sum + (owner.playtime || 0), 0);
                        list.sort((a, b) => getTotalPlaytime(b) - getTotalPlaytime(a));
                    }
                    if(this.sortBy === 'ownership') {
                        // Sort by how many profiles own this game
                        list.sort((a, b) => b._owner_breakdown.length - a._owner_breakdown.length);
                    }
                    if(this.sortBy === 'rating') {
                        list.sort((a,b) => (b.score_pct || -1) - (a.score_pct || -1));
                    }
                    return list;
                }
            }
        }
    </script>
</body>
</html>
"""

def bootstrap_environment():
    templates_dir = resource_path("templates")
    if not os.path.exists(templates_dir):
        os.makedirs(templates_dir)
    with open(os.path.join(templates_dir, "index.html"), "w", encoding="utf-8") as f:
        f.write(INDEX_HTML_CONTENT)

def open_browser():
    webbrowser.open(f"http://127.0.0.1:{PORT}")

def auto_shutdown_watcher():
    global LAST_HEARTBEAT_TIME
    while True:
        time.sleep(2)
        if time.time() - LAST_HEARTBEAT_TIME > 7:
            print("🛑 No tab active. Initiating automatic shutdown sequence...")
            os.kill(os.getpid(), signal.SIGTERM)
            break

def load_profiles_ordered():
    raw = load_json(PROFILES_FILE, {})
    if isinstance(raw, dict):
        return [{"name": k, "steam_id": v} for k, v in raw.items()]
    return raw

def save_profiles_ordered(profile_list):
    save_json(PROFILES_FILE, profile_list)

def load_json(filepath, default):
    if os.path.exists(filepath):
        try:
            with open(filepath, "r") as f:
                return json.load(f)
        except Exception: pass
    return default

def save_json(filepath, data):
    with open(filepath, "w") as f:
        json.dump(data, f, indent=2)

def fetch_games(steam_id: str, api_key: str) -> list:
    if not api_key: return []
    url = "https://api.steampowered.com/IPlayerService/GetOwnedGames/v1/"
    params = {"key": api_key, "steamid": steam_id, "include_appinfo": True, "include_played_free_games": True, "format": "json"}
    try:
        r = requests.get(url, params=params, timeout=10)
        return r.json().get("response", {}).get("games") or []
    except Exception: return []

def fetch_review_score(app_id: int):
    url = f"https://store.steampowered.com/appreviews/{app_id}"
    params = {"json": 1, "language": "all", "purchase_type": "all", "num_per_page": 0}
    try:
        r = requests.get(url, params=params, timeout=5)
        s = r.json().get("query_summary", {})
        pos = s.get("total_positive", 0)
        total = s.get("total_reviews", 0)
        return (round((pos / total) * 100, 1) if total > 0 else None), total, s.get("review_score_desc", "No data")
    except Exception: return None, 0, "No data"

@app.route("/")
def index(): return render_template("index.html")

@app.route("/api/heartbeat", methods=["POST"])
def api_heartbeat():
    global LAST_HEARTBEAT_TIME
    LAST_HEARTBEAT_TIME = time.time()
    return jsonify({"status": "alive"})

@app.route("/api/shutdown", methods=["POST"])
def shutdown():
    os.kill(os.getpid(), signal.SIGTERM)
    return jsonify({"status": "shutdown initiated"})

@app.route("/api/settings", methods=["GET", "POST"])
def api_settings():
    settings = load_json(SETTINGS_FILE, DEFAULT_SETTINGS)
    if request.method == "GET":
        return jsonify(settings)
    elif request.method == "POST":
        data = request.json
        settings["api_key"] = data.get("api_key", "").strip()
        save_json(SETTINGS_FILE, settings)
        return jsonify(settings)

@app.route("/api/profiles", methods=["GET", "POST", "DELETE"])
def api_profiles():
    profiles = load_profiles_ordered()
    if request.method == "GET": 
        return jsonify(profiles)
    elif request.method == "POST":
        data = request.json
        name, sid = data.get("name", "").strip(), data.get("steam_id", "").strip()
        if not name or not sid.isdigit() or len(sid) != 17: return jsonify({"error": "Invalid Profile Data"}), 400
        profiles = [p for p in profiles if p["name"] != name]
        profiles.append({"name": name, "steam_id": sid})
        save_profiles_ordered(profiles)
        return jsonify(profiles)
    elif request.method == "DELETE":
        name = request.args.get("name")
        profiles = [p for p in profiles if p["name"] != name]
        save_profiles_ordered(profiles)
        return jsonify(profiles)

@app.route("/api/profiles/reorder", methods=["POST"])
def api_reorder_profiles():
    profiles = load_profiles_ordered()
    data = request.json
    name, direction = data.get("name"), data.get("direction")
    
    idx = next((i for i, p in enumerate(profiles) if p["name"] == name), None)
    if idx is not None:
        if direction == "up" and idx > 0:
            profiles[idx], profiles[idx - 1] = profiles[idx - 1], profiles[idx]
        elif direction == "down" and idx < len(profiles) - 1:
            profiles[idx], profiles[idx + 1] = profiles[idx + 1], profiles[idx]
        save_profiles_ordered(profiles)
        
    return jsonify(profiles)

@app.route("/api/custom-games-bulk", methods=["POST"])
def api_custom_games_bulk():
    custom_games = load_json(CUSTOM_GAMES_FILE, [])
    data = request.json
    raw_input = data.get("raw_input", "")
    owners = data.get("owners", [])
    
    # Extract unique lines from what was pasted
    titles = [line.strip() for line in raw_input.split('\n') if line.strip()]
    
    # Map out existing titles in lower-case for fast, reliable duplicate checks
    existing_titles_lower = {g["name"].lower() for g in custom_games}
    
    imported_count = 0
    ignored_count = 0
    
    current_time_ms = int(time.time() * 1000)
    for title in titles:
        # Check if the game name already exists in the JSON file
        if title.lower() in existing_titles_lower:
            ignored_count += 1
            continue
            
        new_game = {
            "appid": current_time_ms + imported_count,
            "name": title,
            "img_url": "", 
            "owners": owners,
            "_is_custom": True
        }
        custom_games.append(new_game)
        existing_titles_lower.add(title.lower())
        imported_count += 1
        
    save_json(CUSTOM_GAMES_FILE, custom_games)
    return jsonify({
        "status": "success", 
        "imported_count": imported_count, 
        "ignored_count": ignored_count
    })

@app.route("/api/custom-games", methods=["DELETE"])
def api_custom_games_delete():
    custom_games = load_json(CUSTOM_GAMES_FILE, [])
    game_id = int(request.args.get("id", 0))
    custom_games = [g for g in custom_games if g["appid"] != game_id]
    save_json(CUSTOM_GAMES_FILE, custom_games)
    return jsonify(custom_games)

@app.route("/api/games", methods=["GET"])
def api_games():
    settings = load_json(SETTINGS_FILE, DEFAULT_SETTINGS)
    api_key = settings.get("api_key")
    profiles = load_profiles_ordered()
    profile_choices = request.args.getlist("profile")
    
    profile_lookup = {p["name"]: p["steam_id"] for p in profiles}
    if not profile_choices or any(p not in profile_lookup for p in profile_choices): 
        return jsonify({"error": "Invalid Profile Selection"}), 400
    
    primary_profile = profiles[0]["name"] if profiles else None
    
    all_libraries = {}
    if api_key:
        all_libraries = {name: {g["appid"]: g for g in fetch_games(profile_lookup[name], api_key)} for name in profile_choices}
    else:
        all_libraries = {name: {} for name in profile_choices}
    
    combined_dict = {}
    for name in profile_choices:
        for appid, g in all_libraries[name].items():
            if appid not in combined_dict:
                combined_dict[appid] = {
                    "appid": appid,
                    "name": g.get("name", "Unknown Game"),
                    "img_url": f"https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/{appid}/header.jpg",
                    "store_url": f"https://store.steampowered.com/app/{appid}/",
                    "_owner_breakdown": [],
                    "_unplayed_by_me": True,
                    "_is_custom": False
                }
            
            playtime = g.get("playtime_forever", 0)
            combined_dict[appid]["_owner_breakdown"].append({
                "name": name,
                "playtime": playtime
            })
            
            if name == primary_profile and playtime > 0:
                combined_dict[appid]["_unplayed_by_me"] = False

    # Inject manually registered custom games
    custom_games = load_json(CUSTOM_GAMES_FILE, [])
    for cg in custom_games:
        active_owners = [o for o in cg.get("owners", []) if o in profile_choices]
        if active_owners:
            appid = cg["appid"]
            combined_dict[appid] = {
                "appid": appid,
                "name": cg["name"],
                "img_url": cg.get("img_url") or "https://images.unsplash.com/photo-1538481199705-c710c4e965fc?auto=format&fit=crop&w=460&q=80",
                "store_url": "",
                "_owner_breakdown": [{"name": owner, "playtime": 0} for owner in active_owners],
                "_unplayed_by_me": False,
                "_is_custom": True
            }

    return jsonify(list(combined_dict.values()))

@app.route("/api/ratings", methods=["POST"])
def api_ratings():
    games = request.json.get("games", [])
    settings = load_json(SETTINGS_FILE, DEFAULT_SETTINGS)
    results = {}
    def fetch_one(g):
        pct, total, label = fetch_review_score(g["appid"])
        return g["appid"], {"score_pct": pct, "total_reviews": total, "review_label": label}
    with ThreadPoolExecutor(max_workers=settings["max_workers"]) as executor:
        futures = {executor.submit(fetch_one, g): g for g in games}
        for future in as_completed(futures):
            appid, data = future.result()
            results[appid] = data
    return jsonify(results)

if __name__ == "__main__":
    bootstrap_environment()
    Timer(1.0, open_browser).start()
    
    watcher_thread = Thread(target=auto_shutdown_watcher, daemon=True)
    watcher_thread.start()
    
    app.run(debug=False, port=PORT, use_reloader=False)
