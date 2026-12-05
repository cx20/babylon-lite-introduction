# 5-03 木のスプライト (Sprite Trees) — △（部分対応）

> [第5部：環境改善](./README.md) ・ [全体の目次](../README.md)（共通テンプレート・凡例）

**目的**：村の周囲に `palm.png` のスプライトの木を大量に配置する。

本家の `SpriteManager` / `Sprite` は、Lite では **ビルボードシステム**に置き換えます（Sprites は部分対応 ⚡）。
手順は 4 段階です。

1. **`loadSpriteAtlas(engine, url, { gridSize })`** で画像からアトラスを作る
2. **`createFacingBillboardSystem(atlas, opts)`** でシステムを作る（`facing` = 常時カメラ正対＝本家 `SpriteManager` 相当）
3. **`addBillboardSprite(system, { position, sizeWorld })`** で 1 本ずつ追加する
4. **`addBillboardSystemToScene(scene, system)`** でシーンへ登録する

> ⚠️ **v1.39.3 で登録関数が改名されました**（[#907](https://github.com/BabylonJS/Babylon-Lite/pull/907)、BREAKING）—
> 以前は向きごとに `addFacingBillboardSystem` / `addAxisLockedBillboardSystem` と分かれていましたが、
> **`addBillboardSystemToScene(scene, system)` の 1 本に統合**されました（旧名は互換エイリアス無しで削除）。
> 対になる `removeBillboardSystemFromScene` / `getSceneBillboardSystems` / `onSceneBillboardSystemsChanged` も追加されています。
> システムを**作る**側の `createFacingBillboardSystem` / `createAxisLockedBillboardSystem` は変わりません。

スプライトに使う画像 `palm.png`（透過付き・縦長 512×1024）:

<img src="../../images/getstarted/palmtree.webp" alt="palm.png ヤシの木スプライト" width="90">

> 画像出典：[Babylon.js Documentation](https://doc.babylonjs.com/features/introductionToFeatures/chap5/trees)（CC BY 4.0）

**Lite 移植時の注意点**：

- ⚠️ **`gridSize` は「セルのピクセルサイズ」**（グリッドの分割数ではない）。`palm.png` は 512×1024 なので、
  画像全体を 1 フレームにするには **`gridSize: [512, 1024]`** と書きます。本家 `SpriteManager` の
  `{ width: 512, height: 1024 }`（セルサイズ）に対応します。`[1, 1]` と書くと 1×1 ピクセルのセルに分割されてしまいます。
- **`blendMode` は文字列ではなくブレンド記述子オブジェクト** — 透過 PNG を抜くには `billboardBlendCutout` を渡します
  （`billboardBlendAlpha` / `billboardBlendPremultiplied` / `billboardBlendAdditive` もあります）。
- **`pivot` の既定は中心 `[0.5, 0.5]`** — 底を地面（`y = 0`）へ接地させるには、`position.y` を高さの半分にするか、
  `pivot: [0.5, 1]`（下端＝幹の根元）を指定します。`pivot` の縦はテクスチャ座標（`0` = 画像上端、`1` = 下端）です。
- **スプライトはシーン直下**なので、glTF ルートの x 軸 `-1` 反転（→ [4-01](../04-collisions/4-01-car-crash.md)）は掛かりません。木はワールド座標そのままです。

追加 import：`loadSpriteAtlas, createFacingBillboardSystem, addBillboardSprite, addBillboardSystemToScene, billboardBlendCutout`

```typescript
const PALM_URL = "https://playground.babylonjs.com/textures/palm.png";

async function createScene(engine: EngineContext, canvas: HTMLCanvasElement): Promise<SceneContext> {
  const scene = createSceneContext(engine);

  const camera = createArcRotateCamera(-Math.PI / 2, Math.PI / 2.5, 15, { x: 0, y: 0, z: 0 });
  camera.upperBetaLimit = Math.PI / 2.2;
  scene.camera = camera;
  attachControl(camera, canvas, scene);
  addToScene(scene, createHemisphericLight([1, 1, 0], 1));

  const [village, palmAtlas] = await Promise.all([
    loadGltf(engine, "https://assets.babylonjs.com/meshes/valleyvillage.glb"),
    loadSpriteAtlas(engine, PALM_URL, { gridSize: [512, 1024] }),   // ★セルのピクセルサイズ
    loadSkybox(scene, "https://playground.babylonjs.com/textures/skybox", ".jpg", 150),
  ]);
  addToScene(scene, village);

  // 木のビルボードシステム（常時カメラ正対・透過はカットアウトで抜く）
  const treeSystem = createFacingBillboardSystem(palmAtlas, {
    capacity: 1000,                    // 木 500 本 × 2
    blendMode: billboardBlendCutout,   // ★文字列ではなくブレンド記述子
    alphaCutoff: 0.5,
  });

  // palm.png は縦長（512:1024 = 1:2）。sizeWorld も 1:2 で木らしい縦横比にする
  const TREE_SIZE: [number, number] = [1, 2];
  const TREE_Y = TREE_SIZE[1] / 2;     // pivot が中心なので、底を y=0 に接地させる

  // 本家の乱数配置をそのまま（村の左手前と右奥に散らす）
  for (let i = 0; i < 500; i++) {
    addBillboardSprite(treeSystem, {
      position: [Math.random() * -30, TREE_Y, Math.random() * 20 + 8],
      sizeWorld: TREE_SIZE,
    });
  }
  for (let i = 0; i < 500; i++) {
    addBillboardSprite(treeSystem, {
      position: [Math.random() * 25 + 7, TREE_Y, Math.random() * -35 + 8],
      sizeWorld: TREE_SIZE,
    });
  }

  addBillboardSystemToScene(scene, treeSystem);   // v1.39.3〜（旧 addFacingBillboardSystem）

  return scene;
}
```

<iframe src="https://liteplayground.babylonjs.com/v/1.39.0/snippet/DQXJD5/v/7?embed=runner&embedOrigin=https://cx20.github.io"
        title="Babylon Lite Playground: 5-03 木のスプライト"
        loading="lazy" allow="fullscreen"
        style="width: 100%; height: 480px; border: 0"></iframe>

> 動作確認済みサンプル（Lite Playground・エンジン v1.39.0 固定）: https://liteplayground.babylonjs.com/v/1.39.0/snippet/DQXJD5/v/7
> — このスニペットは **v1.39.2 以前の `addFacingBillboardSystem` のまま**保存されているため、プレビューとリンクは
> **バージョン別 Playground（`/v/1.39.0/`）に固定**しています（v1.39.3 で `addBillboardSystemToScene` に改名され、
> 最新版エンジンでは import エラーになるため。上記コードが最新版に対する正です）。
>
> 本家の `Sprite` は既定サイズ 1 相当ですが、そのままだと村に対して大きいので `sizeWorld = [1, 2]` に縮めています。

## Y 軸ロックにする

`createFacingBillboardSystem` は常にカメラへ正対します（ピッチも追従）。木のように **上下方向は立たせたまま、
水平方向だけカメラを向かせたい**場合は、Y 軸ロック版を使います。

追加 import：`createAxisLockedBillboardSystem, addBillboardSpriteIndex, addBillboardSystemToScene`

```typescript
const trees = createAxisLockedBillboardSystem(palmAtlas, [0, 1, 0], { capacity: 1000 });   // Y 軸ロック

const addTree = (x: number, z: number) =>
  addBillboardSpriteIndex(trees, {
    position: [x, 0, z],
    sizeWorld: [2, 4],
    pivot: [0.5, 1],        // 下端（幹の根元）をアンカー → そのまま地面に立つ
  });

for (let i = 0; i < 200; i++) addTree(Math.random() * -40 - 10, Math.random() * 60 - 30);
for (let i = 0; i < 200; i++) addTree(Math.random() *  40 + 10, Math.random() * 60 - 30);
addBillboardSystemToScene(scene, trees);   // v1.39.3〜（旧 addAxisLockedBillboardSystem）。登録関数は facing と共通
```

> `addBillboardSprite` はハンドルを返し、`addBillboardSpriteIndex` はインデックスを返します。あとから
> 個別に動かす／消すなら前者、追加しっぱなしなら後者で十分です。

## スプライトのアニメーション

スプライトシートのフレームを順に送るアニメーションもできます。村の上空に `ufo.png` を浮かべます。

アニメーションに使うスプライトシート `ufo.png`（640×304・5 列 × 4 行 = 20 コマ）:

<img src="../../images/getstarted/ufo.webp" alt="ufo.png スプライトシート（20コマ）" width="320">

> 画像出典：[Babylon.js Documentation](https://doc.babylonjs.com/features/introductionToFeatures/chap5/trees)（CC BY 4.0）

本家は `SpriteManager` にセルサイズを渡し、`Sprite` に対して `playAnimation(from, to, loop, delayMs)` を呼びます。

```javascript
const mgr = new SpriteManager("UFO", "...ufo.png", 1, { width: 128, height: 76 });
const ufo = new Sprite("ufo", mgr);
ufo.playAnimation(0, 16, true, 125);   // from, to, loop, delayMs
```

Lite では、ビルボードシステムに**スプライトアニメーションマネージャ**を組み合わせます。

1. `loadSpriteAtlas(engine, url, { gridSize: [128, 76] })` — `ufo.png` は 640×304 なので 5 列 × 4 行 = 20 フレーム
2. `addBillboardSprite(...)` の**戻り値（ハンドル）を保持**する
3. `createSpriteAnimationManager()` を作り、`playBillboardSpriteAnimation(mgr, handle, 0, 16, true, 125)` で再生
4. `createAnimationManager({ engine })` に `addSpriteAnimationManager` で結び、`onBeforeRender` で `updateAnimationManager` を呼ぶ

追加 import：`createSpriteAnimationManager, playBillboardSpriteAnimation, createAnimationManager, addSpriteAnimationManager, updateAnimationManager, onBeforeRender`

```typescript
const UFO_URL = "https://assets.babylonjs.com/environments/ufo.png";

const ufoAtlas = await loadSpriteAtlas(engine, UFO_URL, { gridSize: [128, 76] });   // 5 列 × 4 行 = 20 フレーム

const ufoSystem = createFacingBillboardSystem(ufoAtlas, {
  capacity: 1,
  blendMode: billboardBlendCutout,
  alphaCutoff: 0.5,
});

// 本家: position.y = 5, z = 0 / width = 2, height = 1 / 先頭フレーム 0
const ufoHandle = addBillboardSprite(ufoSystem, {
  position: [0, 5, 0],
  sizeWorld: [2, 1],
  frame: 0,
});
addBillboardSystemToScene(scene, ufoSystem);

// 本家 playAnimation(0, 16, true, 125) 相当
const spriteAnim = createSpriteAnimationManager();
playBillboardSpriteAnimation(spriteAnim, ufoHandle, 0, 16, true, 125);

// AnimationManager は自動では進まないので、毎フレーム更新する（→ 3-05 と同じ）
const animationManager = createAnimationManager({ engine });
addSpriteAnimationManager(animationManager, spriteAnim);
onBeforeRender(scene, (deltaMs: number) => {
  updateAnimationManager(animationManager, deltaMs);
});
```

<iframe src="https://liteplayground.babylonjs.com/v/1.39.0/snippet/DQXJD5/v/8?embed=runner&embedOrigin=https://cx20.github.io"
        title="Babylon Lite Playground: 5-03 木のスプライト / スプライトのアニメーション"
        loading="lazy" allow="fullscreen"
        style="width: 100%; height: 480px; border: 0"></iframe>

> 動作確認済みサンプル（Lite Playground・エンジン v1.39.0 固定）: https://liteplayground.babylonjs.com/v/1.39.0/snippet/DQXJD5/v/8
> — こちらも **v1.39.2 以前の `addFacingBillboardSystem` のまま**保存されているため、`/v/1.39.0/` に固定しています（上記コードが最新版に対する正です）。
>
> `gridSize` は木のときと同じく**セルのピクセルサイズ**です。`[128, 76]` はシート 1 コマの大きさで、
> 画像全体（640×304）が自動的に 20 フレームへ分割されます。20 フレームのうち `0`〜`16` を使います。
>
> ハンドル版の `addBillboardSprite` を使うのは、`playBillboardSpriteAnimation` にそのハンドルを渡すためです。
> インデックス版なら `playBillboardSpriteIndexAnimation` を使います。
>
> `AnimationManager` が自動では進まない点は 3-05 と同じで、`onBeforeRender` から `updateAnimationManager(manager, deltaMs)` を呼びます。

---

← [5-02 頭上の空 (Skies Above)](./5-02-skies-above.md) ・ [6-00 パーティクル噴水 (Build a Particle Fountain)](../06-particles/6-00-particle-fountain.md) →
