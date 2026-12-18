# -*- mode: python; coding: utf-8 -*-
"""ExistOS Dump Bridge (edb) standalone SCons build."""

import os

EnsureSConsVersion(4, 0)
EnsurePythonVersion(3, 10)

vars = Variables(None, ARGUMENTS)
vars.AddVariables(
    ("build_dir", "Output directory for build artifacts", "build"),
    BoolVariable("V", "Verbose command output", False),
)

seed = Environment(tools=[], variables=vars)
Help(vars.GenerateHelpText(seed))

BUILD_DIR = str(seed["build_dir"]).rstrip("/\\") or "build"
VERBOSE = bool(seed["V"])

os.makedirs(BUILD_DIR, exist_ok=True)
SConsignFile(os.path.join(BUILD_DIR, ".sconsign"))
Decider("MD5-timestamp")

inherited_env = {
    k: v
    for k, v in os.environ.items()
    if k in ("PATH", "HOME", "USER", "TMPDIR", "TEMP", "TMP")
}

env = Environment(ENV=inherited_env, tools=["default"])
env.Append(
    CXXFLAGS=["-O2", "-std=gnu++11"],
    CPPPATH=[Dir("#")],
)
if not VERBOSE:
    env["CXXCOMSTR"] = "  [CXX]     $TARGET"
    env["LINKCOMSTR"] = "  [LD]      $TARGET"

sources = ["EDBInterface.cpp", "main.cpp"]
objs = [
    env.Object(target=f"#/{BUILD_DIR}/obj/{os.path.splitext(src)[0]}.o", source=File(f"#/{src}"))[0]
    for src in sources
]

edb = env.Program(target=f"#/{BUILD_DIR}/edb", source=objs)[0]
Default(edb)
Alias("edb", edb)
