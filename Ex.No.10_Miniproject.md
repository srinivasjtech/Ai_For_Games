# Ex.No: 10 – IMPLEMENTATION OF 2D TURN BASED STRATEGY GAME

## **DATE:** 06-12-2026

## **REGISTER NUMBER:** 212225230276

## AIM:

To develop a 2D turn based strategy battle game named "Grid Skirmish – AI Tactical Battle" using Unity, in which enemy units use Artificial Intelligence to make decisions, move strategically, select targets and attack the player's units.

## ALGORITHM:

1.Start the Unity game development environment.

2.Create a new 2D game project.

3.Generate a 7 × 7 grid-based game board.

4.Create three types of units: Knight, Archer and Scout.

5.Initialize player and enemy teams with different health, movement range and attack power.

6.Allow the player to select units and move them across the grid.

7.Calculate the reachable positions using Breadth-First Search (BFS).

8.Implement Utility-Based AI for enemy decision-making.

9.Calculate the AI score based on attack damage, kill bonus, cover bonus, threat and distance.

10.Select the best movement position and attack target based on the highest utility score.

11.Display enemy decisions and scores on the game screen.

12.Continue alternating player and enemy turns until one team is defeated.

13.Display the winning team and stop the game.

## PROGRAM:

### GridSkirmishVisual.cs

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;
using UnityEngine;
using UnityEngine.Tilemaps;
using Random = UnityEngine.Random;

// Attach to any GameObject (for example an empty one) and press Play.
public class GridSkirmishVisual : MonoBehaviour
{
    const int N = 7;

    class Unit
    {
        public string Name;
        public bool IsPlayer, Done;
        public Vector2Int Pos;
        public int Hp, MaxHp, Move, Range, Damage;
        public SpriteRenderer View;
    }

    class Plan
    {
        public Vector2Int Tile;
        public Unit Target;
        public float Score;
        public int Attack, Cover, Threat;
    }

    [Header("Utility AI weights (try changing these)")]
    public float attackWeight = 4f;
    public float killBonus = 20f;
    public float coverBonus = 3f;
    public float threatWeight = 0.4f;
    public float lowHealthThreatWeight = 1.5f;
    public float distanceWeight = 1.5f;

    readonly HashSet<Vector2Int> rocks = new HashSet<Vector2Int>
        { new Vector2Int(2, 3), new Vector2Int(4, 3), new Vector2Int(3, 5) };
    readonly HashSet<Vector2Int> forest = new HashSet<Vector2Int>
        { new Vector2Int(1, 4), new Vector2Int(5, 2), new Vector2Int(3, 3), new Vector2Int(5, 5), new Vector2Int(1, 1) };
    static readonly Vector2Int[] Directions =
        { Vector2Int.up, Vector2Int.down, Vector2Int.left, Vector2Int.right };

    readonly List<Unit> units = new List<Unit>();
    readonly List<string> aiLog = new List<string>();
    Unit selected;
    bool hasMoved, gameOver, busy;   // busy = an animation is playing
    int turn;
    string message;

    public float secondsPerStep = 0.15f;

    Camera cam;
    Tilemap board;

    void Start()
    {
        Screen.orientation = ScreenOrientation.LandscapeLeft;   // phones: stay sideways
        BuildScene();
        NewGame();
    }

    void NewGame()
    {
        StopAllCoroutines();
        busy = false;
        foreach (Unit u in units) Destroy(u.View.gameObject);
        units.Clear();
        aiLog.Clear();
        AddTeams("Knight", 3, 12, 3, 1, 4);
        AddTeams("Archer", 1, 8, 2, 3, 3);
        AddTeams("Scout", 5, 9, 4, 1, 3);
        selected = null;
        hasMoved = gameOver = false;
        turn = 1;
        message = "Turn 1: your move.";
        foreach (Unit u in units) CreateView(u);
    }

    // ---------- Scene and sprites, all generated in code ----------
    void BuildScene()
    {
        cam = Camera.main;
        if (cam == null) cam = new GameObject("Main Camera") { tag = "MainCamera" }.AddComponent<Camera>();
        cam.orthographic = true;
        cam.clearFlags = CameraClearFlags.SolidColor;
        cam.backgroundColor = new Color(0.08f, 0.13f, 0.24f);

        var grid = new GameObject("Board").AddComponent<Grid>();
        var map = new GameObject("Tilemap");
        map.transform.SetParent(grid.transform);
        board = map.AddComponent<Tilemap>();
        map.AddComponent<TilemapRenderer>();

        var tile = ScriptableObject.CreateInstance<Tile>();
        tile.sprite = MakeSprite((x, y) => Mathf.Max(Mathf.Abs(x), Mathf.Abs(y)) < 0.94f);
        for (int x = 0; x < N; x++)
            for (int y = 0; y < N; y++)
            {
                var cell = new Vector3Int(x, y, 0);
                board.SetTile(cell, tile);
                board.SetTileFlags(cell, TileFlags.None);   // allows recolouring

                var p = new Vector2Int(x, y);
                if (rocks.Contains(p))
                    Decorate(p, MakeSprite((a, b) => a * a + 2 * b * b < 0.5f), new Color(0.3f, 0.32f, 0.38f));
                if (forest.Contains(p))   // a simple tree
                    Decorate(p, MakeSprite((a, b) => b > -0.4f && b < 0.7f && Mathf.Abs(a) < (0.7f - b) * 0.5f
                                                  || b <= -0.4f && b > -0.7f && Mathf.Abs(a) < 0.1f),
                             new Color(0.15f, 0.4f, 0.2f));
            }
    }

    // shape(x, y) says whether a pixel is filled; x and y run from -1 to 1
    static Sprite MakeSprite(Func<float, float, bool> shape)
    {
        const int S = 64;
        var texture = new Texture2D(S, S) { filterMode = FilterMode.Bilinear, wrapMode = TextureWrapMode.Clamp };
        for (int i = 0; i < S; i++)
            for (int j = 0; j < S; j++)
                texture.SetPixel(i, j, shape((i + 0.5f) / S * 2 - 1, (j + 0.5f) / S * 2 - 1) ? Color.white : Color.clear);
        texture.Apply();
        return Sprite.Create(texture, new Rect(0, 0, S, S), new Vector2(0.5f, 0.5f), S);
    }

    static Vector3 World(Vector2Int p) { return new Vector3(p.x + 0.5f, p.y + 0.5f, 0); }

    SpriteRenderer Decorate(Vector2Int p, Sprite sprite, Color color)
    {
        var renderer = new GameObject("Sprite").AddComponent<SpriteRenderer>();
        renderer.sprite = sprite;
        renderer.color = color;
        renderer.sortingOrder = 1;
        renderer.transform.position = World(p);
        return renderer;
    }

    // Knight = shield, Archer = triangle, Scout = diamond
    void CreateView(Unit u)
    {
        Func<float, float, bool> shape;
        if (u.Name == "Knight") shape = (x, y) => Mathf.Abs(x) < 0.6f && y < 0.65f && y > Mathf.Abs(x) - 0.7f;
        else if (u.Name == "Archer") shape = (x, y) => y > -0.6f && Mathf.Abs(x) < (0.7f - y) * 0.55f;
        else shape = (x, y) => Mathf.Abs(x) + Mathf.Abs(y) < 0.7f;

        u.View = Decorate(u.Pos, MakeSprite(shape), Color.white);
        u.View.name = (u.IsPlayer ? "Player " : "Enemy ") + u.Name;
        u.View.sortingOrder = 2;
    }

    // Keeps colours, visibility and the camera up to date
    void Update()
    {
        // Fit the board into the left 62% of the window; the rest is for the text panel
        float size = Mathf.Max(3.8f, 7.4f / (1.24f * cam.aspect));
        cam.orthographicSize = size;
        cam.transform.position = new Vector3(-0.2f + size * cam.aspect, 3.5f, -10);

        List<Vector2Int> moves = selected != null && !hasMoved && !busy ? Reachable(selected) : new List<Vector2Int>();
        for (int x = 0; x < N; x++)
            for (int y = 0; y < N; y++)
            {
                var p = new Vector2Int(x, y);
                Color color = forest.Contains(p) ? new Color(0.65f, 0.82f, 0.55f) : new Color(0.9f, 0.92f, 0.95f);
                if (moves.Contains(p)) color = new Color(0.95f, 0.76f, 0.3f);
                Unit u = UnitAt(p);
                if (u != null && u == selected) color = new Color(0.55f, 0.85f, 1f);
                if (u != null && selected != null && hasMoved && !u.IsPlayer && Distance(selected.Pos, p) <= selected.Range)
                    color = new Color(1f, 0.55f, 0.5f);
                board.SetColor(new Vector3Int(x, y, 0), color);
            }

        foreach (Unit u in units)
        {
            u.View.enabled = u.Hp > 0;
            Color color = u.IsPlayer ? new Color(0.1f, 0.48f, 0.45f) : new Color(0.72f, 0.26f, 0.23f);
            u.View.color = u.Done ? Color.Lerp(color, Color.gray, 0.65f) : color;
        }
    }

    // ---------- Animation ----------
    // Shortest path, so units walk around rocks and other units
    List<Vector2Int> Path(Unit unit, Vector2Int goal)
    {
        var parent = new Dictionary<Vector2Int, Vector2Int> { { unit.Pos, unit.Pos } };
        var queue = new Queue<Vector2Int>();
        queue.Enqueue(unit.Pos);
        while (queue.Count > 0)
        {
            Vector2Int p = queue.Dequeue();
            foreach (Vector2Int d in Directions)
            {
                Vector2Int next = p + d;
                if (next.x < 0 || next.y < 0 || next.x >= N || next.y >= N) continue;
                if (parent.ContainsKey(next) || rocks.Contains(next) || UnitAt(next) != null) continue;
                parent[next] = p;
                queue.Enqueue(next);
            }
        }
        var path = new List<Vector2Int>();
        for (Vector2Int p = goal; p != unit.Pos; p = parent[p]) path.Insert(0, p);
        return path;
    }

    IEnumerator Slide(Transform t, Vector3 to, float seconds)
    {
        Vector3 from = t.position;
        for (float time = 0; time < seconds; time += Time.deltaTime)
        {
            t.position = Vector3.Lerp(from, to, time / seconds);
            yield return null;
        }
        t.position = to;
    }

    IEnumerator MoveUnit(Unit u, Vector2Int goal)
    {
        foreach (Vector2Int step in Path(u, goal))
            yield return Slide(u.View.transform, World(step), secondsPerStep);
        u.Pos = goal;
    }

    // Lunge towards the target, apply damage, step back
    IEnumerator AnimateAttack(Unit attacker, Unit defender, List<string> output)
    {
        Vector3 home = World(attacker.Pos);
        yield return Slide(attacker.View.transform, Vector3.Lerp(home, World(defender.Pos), 0.4f), 0.12f);
        output.Add(Attack(attacker, defender));
        yield return Slide(attacker.View.transform, home, 0.12f);
    }

    void AddTeams(string name, int x, int hp, int move, int range, int damage)
    {
        foreach (bool isPlayer in new[] { true, false })
        {
            units.Add(new Unit
            {
                Name = name, IsPlayer = isPlayer,
                Pos = isPlayer ? new Vector2Int(x, 0) : new Vector2Int(N - 1 - x, N - 1),
                Hp = hp, MaxHp = hp, Move = move, Range = range, Damage = damage
            });
        }
    }

    // ---------- Rules ----------
    List<Unit> Alive(bool isPlayer) { return units.Where(u => u.IsPlayer == isPlayer && u.Hp > 0).ToList(); }
    Unit UnitAt(Vector2Int p) { return units.FirstOrDefault(u => u.Hp > 0 && u.Pos == p); }
    static int Distance(Vector2Int a, Vector2Int b) { return Mathf.Abs(a.x - b.x) + Mathf.Abs(a.y - b.y); }
    int DamageDealt(Unit attacker, Unit defender) { return attacker.Damage - (forest.Contains(defender.Pos) ? 1 : 0); }

    // Breadth-first search: every tile the unit can reach this turn
    List<Vector2Int> Reachable(Unit unit)
    {
        var steps = new Dictionary<Vector2Int, int> { { unit.Pos, 0 } };
        var queue = new Queue<Vector2Int>();
        queue.Enqueue(unit.Pos);
        while (queue.Count > 0)
        {
            Vector2Int p = queue.Dequeue();
            if (steps[p] >= unit.Move) continue;
            foreach (Vector2Int d in Directions)
            {
                Vector2Int next = p + d;
                if (next.x < 0 || next.y < 0 || next.x >= N || next.y >= N) continue;
                if (steps.ContainsKey(next) || rocks.Contains(next) || UnitAt(next) != null) continue;
                steps[next] = steps[p] + 1;
                queue.Enqueue(next);
            }
        }
        return steps.Keys.ToList();
    }

    string Attack(Unit attacker, Unit defender)
    {
        int damage = DamageDealt(attacker, defender);
        defender.Hp -= damage;
        if (Alive(true).Count == 0 || Alive(false).Count == 0) gameOver = true;
        return attacker.Name + " hits " + defender.Name + " for " + damage + (defender.Hp <= 0 ? " and defeats it." : ".");
    }

    // ---------- Player turn ----------
    void ClickTile(Vector2Int p)
    {
        if (gameOver || busy) return;
        Unit clicked = UnitAt(p);

        if (selected != null && hasMoved)
        {
            if (clicked == selected) Finish(selected.Name + " waits.");
            else if (clicked != null && !clicked.IsPlayer && Distance(selected.Pos, p) <= selected.Range)
                StartCoroutine(PlayerAttack(clicked));
            return;
        }

        if (selected != null && (clicked == selected || Reachable(selected).Contains(p)))
        {
            StartCoroutine(PlayerMove(p));
            return;
        }

        if (clicked != null && clicked.IsPlayer && !clicked.Done)
        {
            selected = clicked;
            message = clicked.Name + " selected. Choose an orange tile.";
        }
    }

    IEnumerator PlayerMove(Vector2Int goal)
    {
        busy = true;
        yield return MoveUnit(selected, goal);
        busy = false;
        hasMoved = true;
        if (!Alive(false).Any(e => Distance(selected.Pos, e.Pos) <= selected.Range))
            Finish(selected.Name + " moved.");
        else
            message = "Click a red-tiled enemy to attack, or your unit to wait.";
    }

    IEnumerator PlayerAttack(Unit target)
    {
        busy = true;
        var output = new List<string>();
        yield return AnimateAttack(selected, target, output);
        busy = false;
        Finish(output[0]);
    }

    void Finish(string result)
    {
        selected.Done = true;
        selected = null;
        hasMoved = false;
        message = gameOver ? "You win!" : result;
        if (!gameOver && Alive(true).All(u => u.Done)) StartCoroutine(EnemyTurn());
    }

    // ---------- Utility AI ----------
    // Score every (tile, target) pair and keep the best one
    Plan Choose(Unit enemy)
    {
        Plan best = null;
        List<Unit> foes = Alive(true);
        foreach (Vector2Int tile in Reachable(enemy))
        {
            int threat = foes.Where(f => Distance(tile, f.Pos) <= f.Move + f.Range).Sum(f => f.Damage);
            int cover = forest.Contains(tile) ? 1 : 0;
            int nearest = foes.Min(f => Distance(tile, f.Pos));

            var targets = new List<Unit> { null };   // null means "do not attack"
            targets.AddRange(foes.Where(f => Distance(tile, f.Pos) <= enemy.Range));

            foreach (Unit target in targets)
            {
                float attack = 0;
                if (target != null)
                {
                    int damage = DamageDealt(enemy, target);
                    attack = damage * attackWeight
                           + (target.Hp <= damage ? killBonus : 0)
                           + (target.MaxHp - target.Hp);
                }
                float score = attack
                            + cover * coverBonus
                            - threat * (enemy.Hp <= 5 ? lowHealthThreatWeight : threatWeight)
                            - nearest * distanceWeight
                            + Random.value * 0.5f;
                if (best == null || score > best.Score)
                    best = new Plan { Tile = tile, Target = target, Score = score,
                                      Attack = (int)attack, Cover = (int)(cover * coverBonus), Threat = threat };
            }
        }
        return best;
    }

    IEnumerator EnemyTurn()
    {
        busy = true;
        message = "Enemy turn...";
        selected = null;
        hasMoved = false;
        aiLog.Clear();
        foreach (Unit enemy in Alive(false))
        {
            if (gameOver) break;
            Plan plan = Choose(enemy);
            yield return new WaitForSeconds(0.25f);
            yield return MoveUnit(enemy, plan.Tile);
            string line = enemy.Name + ": score " + plan.Score.ToString("0") + " (attack " + plan.Attack +
                          ", cover " + plan.Cover + ", threat " + plan.Threat + ")";
            if (plan.Target != null)
            {
                var output = new List<string>();
                yield return AnimateAttack(enemy, plan.Target, output);
                line += ". " + output[0];
            }
            aiLog.Add(line);
        }
        foreach (Unit u in units) u.Done = false;
        if (!gameOver) turn++;
        message = gameOver ? (Alive(true).Count > 0 ? "You win!" : "The enemy wins.") : "Turn " + turn + ": your move.";
        busy = false;
    }

    // ---------- Text panel and mouse input ----------
    // IMGUI events work with both the old and new Unity input systems
    void OnGUI()
    {
        Event e = Event.current;
        if (e.type == EventType.MouseDown && e.button == 0)
        {
            Vector3 world = cam.ScreenToWorldPoint(new Vector3(e.mousePosition.x, Screen.height - e.mousePosition.y, 10));
            var p = new Vector2Int(Mathf.FloorToInt(world.x), Mathf.FloorToInt(world.y));
            if (p.x >= 0 && p.y >= 0 && p.x < N && p.y < N) ClickTile(p);
        }

        float scale = Mathf.Min(Screen.width / 800f, Screen.height / 450f);

        // Health numbers under each unit
        var centred = new GUIStyle(GUI.skin.label) { alignment = TextAnchor.MiddleCenter, fontStyle = FontStyle.Bold };
        centred.fontSize = Mathf.RoundToInt(13 * scale);
        centred.normal.textColor = Color.black;
        foreach (Unit u in units.Where(unit => unit.Hp > 0))
        {
            Vector3 s = cam.WorldToScreenPoint(u.View.transform.position + Vector3.down * 0.34f);
            GUI.Label(new Rect(s.x - 40 * scale, Screen.height - s.y - 10 * scale, 80 * scale, 20 * scale), u.Hp + "/" + u.MaxHp, centred);
        }

        GUI.matrix = Matrix4x4.Scale(new Vector3(scale, scale, 1));
        GUI.Label(new Rect(500, 10, 290, 40), message);
        GUI.enabled = !busy && !gameOver;
        if (GUI.Button(new Rect(500, 55, 100, 30), "End turn")) StartCoroutine(EnemyTurn());
        GUI.enabled = true;
        if (GUI.Button(new Rect(610, 55, 100, 30), "New game")) NewGame();
        GUI.Label(new Rect(500, 95, 290, 130),
            "Shield = Knight: move 3, range 1, damage 4\nTriangle = Archer: move 2, range 3, damage 3\n" +
            "Diamond = Scout: move 4, range 1, damage 3\nTrees reduce damage taken by 1.\nRocks block movement.");
        GUI.Label(new Rect(500, 230, 290, 250), "Why the enemy did that:\n\n" + string.Join("\n\n", aiLog));
    }
}

```

## OUTPUT:

<img width="905" height="437" alt="Screenshot 2026-12-07 082105" src="https://github.com/user-attachments/assets/1e66d806-7ea8-4a44-9005-5c626deaedc2" />

<img width="1917" height="1018" alt="Screenshot 2026-12-07 082122" src="https://github.com/user-attachments/assets/09150b9b-484f-4a11-aed7-6a4b68d5d586" />


## RESULT:

Thus, the 2D Turn based strategy game "Grid Skirmish – AI Tactical Battle" was successfully developed using Unity and implemented using Artificial Intelligence techniques such as Utility-Based Decision Making and Breadth-First Search (BFS).
