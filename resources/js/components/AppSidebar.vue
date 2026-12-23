<script setup lang="ts">
import { Link, usePage } from '@inertiajs/vue3';
import { BookOpen, FolderGit2, LayoutGrid,ChartBarStacked, Laptop, MapPinHouse, Factory } from '@lucide/vue';
import AppLogo from '@/components/AppLogo.vue';
import NavFooter from '@/components/NavFooter.vue';
import NavMain from '@/components/NavMain.vue';
import NavUser from '@/components/NavUser.vue';
import {
    Sidebar,
    SidebarContent,
    SidebarFooter,
    SidebarHeader,
    SidebarMenu,
    SidebarMenuButton,
    SidebarMenuItem,
} from '@/components/ui/sidebar';
import { dashboard } from '@/routes';
import { index as manufacturers } from '@/routes/manufacturers';
import { index as categories } from '@/routes/categories';
import { index as locations } from '@/routes/locations';
import { index as assets } from '@/routes/assets';
import type { NavItem } from '@/types';
import { computed } from 'vue';

const mainNavItems: NavItem[] = [
    {
        title: 'Dashboard',
        href: dashboard(),
        icon: LayoutGrid,
        roles: ['super_admin','inventory_manager','inventory_user'],
    },
    {
        title: 'Asset',
        href: assets(),
        icon: Laptop,
        roles: ['super_admin','inventory_user'],
    },
    {
        title: 'Category',
        href: categories(),
        icon: ChartBarStacked,
        roles: ['super_admin'],
    },
    {
        title: 'Location',
        href: locations(),
        icon: MapPinHouse,
        roles: ['super_admin','inventory_manager'],
    },
    {
        title: 'Manufacturer',
        href: manufacturers(),
        icon: Factory,
        roles: ['super_admin','inventory_manager'],
    },
];

const footerNavItems: NavItem[] = [
    {
        title: 'Repository',
        href: 'https://github.com/laravel/vue-starter-kit',
        icon: FolderGit2,
    },
    {
        title: 'Documentation',
        href: 'https://laravel.com/docs/starter-kits#vue',
        icon: BookOpen,
    },
];

const page= usePage();
const userRole = computed(() => page.props.auth?.user?.role ?? null);
console.log('User Role:', userRole.value); // Log the user role for debugging
const filteredNavItems = computed(() => {
    const role = userRole.value;
    return mainNavItems.filter((item) => {
        if (!item.roles) {
            return true; // No roles means it's accessible to everyone
        }
        return role !== null && item.roles.includes(role);
    })
});
</script>

<template>
    <Sidebar collapsible="icon" variant="inset">
        <SidebarHeader>
            <SidebarMenu>
                <SidebarMenuItem>
                    <SidebarMenuButton size="lg" as-child>
                        <Link :href="dashboard()">
                            <AppLogo />
                        </Link>
                    </SidebarMenuButton>
                </SidebarMenuItem>
            </SidebarMenu>
        </SidebarHeader>

        <SidebarContent>
            <NavMain :items="filteredNavItems" />
        </SidebarContent>

        <SidebarFooter>
            <NavFooter :items="footerNavItems" />
            <NavUser />
        </SidebarFooter>
    </Sidebar>
    <slot />
</template>