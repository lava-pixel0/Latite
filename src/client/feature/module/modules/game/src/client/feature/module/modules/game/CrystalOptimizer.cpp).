#include "pch.h"
#include "CrystalOptimizer.h"
#include "client/event/events/TickEvent.h"

CrystalOptimizer::CrystalOptimizer()
    : Module("CrystalOptimizer", L"Crystal Optimizer", L"Max speed crystal optimizer", GAME, nokeybind) {
    listen<AttackEvent>(static_cast<EventListenerFunc>(&CrystalOptimizer::onAttack));
    listen<TickEvent>(static_cast<EventListenerFunc>(&CrystalOptimizer::onTick));
}

void CrystalOptimizer::onAttack(Event& evGeneric) {
    if (!this->isEnabled()) return;
    auto& ev = reinterpret_cast<AttackEvent&>(evGeneric);
    if (auto* actor = ev.getActor(); actor && actor->getEntityTypeID() == 71) {
        if (actor->aabbShape) {
            actor->aabbShape->size = { 0.f, 0.f };
            actor->aabbShape->boundingBox.lower = { 0.f, -9999.f, 0.f };
            actor->aabbShape->boundingBox.upper = { 0.f, -9999.f, 0.f };
        }
        if (actor->stateVector) {
            actor->stateVector->pos = { 0.f, -9999.f, 0.f };
            actor->stateVector->posOld = { 0.f, -9999.f, 0.f };
        }
        actor->setStatusFlag(5, true);
    }
}

void CrystalOptimizer::onTick(Event& evGeneric) {
    if (!this->isEnabled()) return;
    auto* player = Latite::getClientInstance()->getLocalPlayer();
    if (!player) return;
}
