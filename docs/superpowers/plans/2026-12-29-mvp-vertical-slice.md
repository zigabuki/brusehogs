# MVP Vertical Slice Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Построить играбельный MVP-цикл «яблоня → сбор → склад → еда/сон».

**Architecture:** Чистая библиотека .NET симулирует детерминированный мир и принимает команды; Godot 4 с C# отображает состояние и отправляет команды. Между ними не должно быть прямого доступа к Node или внутреннему состоянию.

**Tech Stack:** Godot 4, C#, .NET, xUnit.

## Global Constraints

- Симуляция должна быть отделена от Godot UI.
- При фиксированном seed работа должна быть детерминированной.
- Резервирование предметов и задач должно исключать двойное использование.
- Запасы не должны становиться отрицательными.
- Не внедрять LLM в поведение персонажей.
- Не добавлять товары и системы вне MVP.
- Тон и лор сохраняются с приоритетом над гипотезами.

---

### Task 1: Создать решения проекта и каркас решения

**Files:**
- Create: `Brusehogs.sln`
- Create: `src/Simulation/Simulation.csproj`
- Create: `src/Game/Game.csproj`
- Create: `tests/Simulation.Tests/Simulation.Tests.csproj`

**Interfaces:**
- Consumes: глобальные ограничения из этой спецификации.
- Produces: компилируемое решение без реализационной логики.

- [ ] **Step 1: Создать решение и проекты**

```bash
dotnet new sln -n Brusehogs
dotnet new classlib -n Simulation -o src/Simulation
dotnet new xunit -n Simulation.Tests -o tests/Simulation.Tests
dotnet sln Brusehogs.sln add src/Simulation/Simulation.csproj tests/Simulation.Tests/Simulation.Tests.csproj
```

- [ ] **Step 2: Добавить ссылку тестового проекта на Simulation**

```bash
dotnet add tests/Simulation.Tests/Simulation.Tests.csproj reference src/Simulation/Simulation.csproj
```

- [ ] **Step 3: Проверить сборку**

Run: `dotnet build Brusehogs.sln`

Expected: build succeeds with 0 failures.

- [ ] **Step 4: Зафиксировать каркас**

```bash
git add Brusehogs.sln src/Simulation src/Game tests/Simulation.Tests
git commit -m "feat: scaffold simulation solution"
```

### Task 2: Добавить детерминированный WorldState

**Files:**
- Create: `src/Simulation/WorldState.cs`
- Create: `src/Simulation/SimulationClock.cs`
- Test: `tests/Simulation.Tests/WorldStateTests.cs`

**Interfaces:**
- Consumes: seed и фиксированный шаг tick.
- Produces: `WorldState.Create(seed)`, `Tick()`, `CurrentTick`, `Seed`.

- [ ] **Step 1: Написать тест воспроизводимости**

```csharp
[Fact]
public void FixedSeedProducesSameStateAfterTicks()
{
    var first = WorldState.Create(1234);
    var second = WorldState.Create(1234);

    for (var tick = 0; tick < 100; tick++)
    {
        first.Tick();
        second.Tick();
    }

    Assert.Equal(first.GetStateHash(), second.GetStateHash());
}
```

- [ ] **Step 2: Запустить тест и проверить падение**

Run: `dotnet test tests/Simulation.Tests/Simulation.Tests.csproj --filter FixedSeedProducesSameStateAfterTicks`

Expected: FAIL because `WorldState` is not implemented.

- [ ] **Step 3: Реализовать минимальный WorldState**

Реализация должна хранить seed, tick и детерминированно применять операции по фиксированному шагу.

- [ ] **Step 4: Запустить тест**

Run: `dotnet test tests/Simulation.Tests/Simulation.Tests.csproj --filter FixedSeedProducesSameStateAfterTicks`

Expected: PASS.

- [ ] **Step 5: Зафиксировать**

```bash
git add src/Simulation/WorldState.cs src/Simulation/SimulationClock.cs tests/Simulation.Tests/WorldStateTests.cs
git commit -m "feat: add deterministic world state"
```

### Task 3: Реализовать склад, предметы и резервирование

**Files:**
- Create: `src/Simulation/Inventory.cs`
- Create: `src/Simulation/ReservationStore.cs`
- Test: `tests/Simulation.Tests/InventoryTests.cs`

**Interfaces:**
- Consumes: стабильные ID предметов.
- Produces: `TryReserve(itemId, quantity)`, `CommitReservation()`, `CancelReservation()`, `GetQuantity(itemId)`.

- [ ] **Step 1: Написать тест двойного резервирования**

```csharp
[Fact]
public void OneItemCanOnlyBeReservedOnce()
{
    var inventory = new Inventory();
    inventory.Add("apple-1", 1);
    var reservations = new ReservationStore();

    Assert.True(reservations.TryReserve("apple-1", 1, "worker-1"));
    Assert.False(reservations.TryReserve("apple-1", 1, "worker-2"));
}
```

- [ ] **Step 2: Подтвердить падение теста**

Run: `dotnet test tests/Simulation.Tests/Simulation.Tests.csproj --filter OneItemCanOnlyBeReservedOnce`

Expected: FAIL before implementation.

- [ ] **Step 3: Реализовать инвентарь и резервирования**

Запрещать резервирование неподходящего или уже зарезервированного предмета. Не допускать отрицательные quantities.

- [ ] **Step 4: Запустить тесты**

Run: `dotnet test tests/Simulation.Tests/Simulation.Tests.csproj --filter "InventoryTests|WorldStateTests"`

Expected: PASS.

- [ ] **Step 5: Зафиксировать**

```bash
git add src/Simulation/Inventory.cs src/Simulation/ReservationStore.cs tests/Simulation.Tests/InventoryTests.cs
git commit -m "feat: add inventory reservations"
```

### Task 4: Реализовать минимальные потребности персонажа

**Files:**
- Create: `src/Simulation/Character.cs`
- Create: `src/Simulation/Need.cs`
- Create: `src/Simulation/CharacterState.cs`
- Test: `tests/Simulation.Tests/CharacterTests.cs`

**Interfaces:**
- Consumes: tick, ID, имя, позиция и зона сна.
- Produces: `Character.TryEat()`, `Character.TrySleep()`, `Character.GetNeedState()`.

- [ ] **Step 1: Написать тест сна и еды**

```csharp
[Fact]
public void EatingRestoresHungerAndSleepingRestoresRest()
{
    var character = Character.Create("worker-1", "Миша");
    character.Needs.Hunger.SetCurrent(20);
    character.Needs.Rest.SetCurrent(20);

    Assert.True(character.TryEat(10));
    Assert.Equal(30, character.Needs.Hunger.Current);
    Assert.True(character.TrySleep(10));
    Assert.Equal(30, character.Needs.Rest.Current);
}
```

- [ ] **Step 2: Запустить тест до реализации**

Run: `dotnet test tests/Simulation.Tests/Simulation.Tests.csproj --filter EatingRestoresHungerAndSleepingRestoresRest`

Expected: FAIL.

- [ ] **Step 3: Реализовать минимальные потребности**

Добавить масштаб потребностей и граничные значения. Пищу и сон брать только в допустимых зонах и при наличии ресурса.

- [ ] **Step 4: Запустить тесты потребностей**

Run: `dotnet test tests/Simulation.Tests/Simulation.Tests.csproj --filter CharacterTests`

Expected: PASS.

- [ ] **Step 5: Зафиксировать**

```bash
git add src/Simulation/Character.cs src/Simulation/Need.cs src/Simulation/CharacterState.cs tests/Simulation.Tests/CharacterTests.cs
git commit -m "feat: add character needs"
```

### Task 5: Реализовать доску работ и сбор яблок

**Files:**
- Create: `src/Simulation/Jobs/Job.cs`
- Create: `src/Simulation/Jobs/JobBoard.cs`
- Create: `src/Simulation/Jobs/HarvestAppleJob.cs`
- Test: `tests/Simulation.Tests/JobBoardTests.cs`

**Interfaces:**
- Consumes: персонаж, яблоня, склад, резервирования.
- Produces: `JobBoard.Publish(job)`, `TryAssign(character)`, `Complete()`, `IdleReason`.

- [ ] **Step 1: Написать тест единственного назначения задачи**

```csharp
[Fact]
public void OneJobCannotBeAssignedToTwoCharacters()
{
    var board = new JobBoard();
    var job = board.Publish(new HarvestAppleJob("job-1", "apple-tree-1"));

    Assert.True(board.TryAssign(job.Id, "worker-1"));
    Assert.False(board.TryAssign(job.Id, "worker-2"));
}
```

- [ ] **Step 2: Проверить падение**

Run: `dotnet test tests/Simulation.Tests/Simulation.Tests.csproj --filter OneJobCannotBeAssignedToTwoCharacters`

Expected: FAIL.

- [ ] **Step 3: Реализовать доску работ**

Выбор должен учитывать приоритет, навык и расстояние. Сбой освобождает задачу и ресурсы.

- [ ] **Step 4: Запустить тесты доски работ**

Run: `dotnet test tests/Simulation.Tests/Simulation.Tests.csproj --filter JobBoardTests`

Expected: PASS.

- [ ] **Step 5: Зафиксировать**

```bash
git add src/Simulation/Jobs tests/Simulation.Tests/JobBoardTests.cs
git commit -m "feat: add job board and apple harvesting"
```

### Task 6: Реализовать сохраняемое состояние

**Files:**
- Create: `src/Simulation/SaveData.cs`
- Create: `src/Simulation/SaveLoad.cs`
- Test: `tests/Simulation.Tests/SaveLoadTests.cs`

**Interfaces:**
- Consumes: `WorldState`.
- Produces: `SaveLoad.Save(state, stream)`, `SaveLoad.Load(stream)`.

- [ ] **Step 1: Написать тест сохранения и загрузки**

```csharp
[Fact]
public void SaveLoadRestoresInventoryNeedsAndTick()
{
    var state = WorldState.Create(1234);
    using var stream = new MemoryStream();

    SaveLoad.Save(state, stream);
    stream.Position = 0;
    var restored = SaveLoad.Load(stream);

    Assert.Equal(state.CurrentTick, restored.CurrentTick);
    Assert.Equal(state.Inventory.GetStateHash(), restored.Inventory.GetStateHash());
}
```

- [ ] **Step 2: Проверить падение**

Run: `dotnet test tests/Simulation.Tests/Simulation.Tests.csproj --filter SaveLoadRestoresInventoryNeedsAndTick`

Expected: FAIL.

- [ ] **Step 3: Реализовать JSON-сохранение с schemaVersion**

Сохранять seed, tick, персонажей, здания, предметы, задачи и значимые события.

- [ ] **Step 4: Запустить тест сохранения**

Run: `dotnet test tests/Simulation.Tests/Simulation.Tests.csproj --filter SaveLoadTests`

Expected: PASS.

- [ ] **Step 5: Зафиксировать**

```bash
git add src/Simulation/SaveData.cs src/Simulation/SaveLoad.cs tests/Simulation.Tests/SaveLoadTests.cs
git commit -m "feat: add save and load"
```

### Task 7: Подключить minimal Godot UI

**Files:**
- Create: `src/Game/project.godot`
- Create: `src/Game/Main.cs`
- Create: `src/Game/Main.tscn`
- Create: `src/Game/SimulationBridge.cs`
- Modify: `src/Game/Game.csproj`

**Interfaces:**
- Consumes: публичные snapshot-методы и команды `WorldState`.
- Produces: сцена с паузой, ускорением, инвентарём и списком персонажей.

- [ ] **Step 1: Создать Godot-проект**

Создать `.csproj` как Godot C# project и подключить ссылку на `Simulation`.

- [ ] **Step 2: Реализовать Bridge**

`SimulationBridge` получает только snapshots и передает команды через валидированные методы `WorldState`.

- [ ] **Step 3: Проверить сборку**

Run: `dotnet build src/Game/Game.csproj`

Expected: build succeeds without simulation UI coupling.

- [ ] **Step 4: Проверить ручной сценарий**

Запустить Godot, выбрать сбор яблок, ускорить время и убедиться, что яблоки поступают на склад, персонажи едят и спят.

Expected: состояние меняется без отрицательных запасов и бесконечных задач.

- [ ] **Step 5: Зафиксировать**

```bash
git add src/Game
git commit -m "feat: add minimal Godot MVP interface"
```

### Task 8: Провести финальную проверку MVP

**Files:**
- Modify: `README.md`
- Create: `tests/Simulation.Tests/MvpAcceptanceTests.cs`

**Interfaces:**
- Consumes: все публичные интерфейсы предыдущих задач.
- Produces: автоматическую проверку основных критериев приёмки.

- [ ] **Step 1: Добавить acceptance-тест полного цикла**

Проверить сбор яблока, доставку на склад, потребление еды и восстановление сна.

- [ ] **Step 2: Запустить полный набор тестов**

Run: `dotnet test Brusehogs.sln`

Expected: 0 failures.

- [ ] **Step 3: Проверить ускоренный цикл**

Run: автоматический тест на 1000 дней.

Expected: 0 violations; item quantities remain non-negative.

- [ ] **Step 4: Обновить README**

Указать команды сборки, запуска и тестирования MVP.

- [ ] **Step 5: Зафиксировать и отправить**

```bash
git add README.md tests/Simulation.Tests/MvpAcceptanceTests.cs
git commit -m "test: verify MVP vertical slice"
git push origin main
```
